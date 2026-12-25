# deva-field-visit-s <!doctype html>
<html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#d9271c"><title>Deva</title>
<link rel="manifest" href="manifest.webmanifest"><link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<style>
:root{--red:#d9271c;--ink:#202124;--muted:#667085;--line:#e5e7eb;--bg:#f4f5f7}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
header{background:var(--red);color:white;padding:17px 16px;position:sticky;top:0;z-index:500}header h1{font-size:19px;margin:0 0 3px}header p{margin:0;font-size:12px;opacity:.9}
main{max-width:940px;margin:auto;padding:14px}nav{display:flex;gap:8px;overflow:auto;margin:0 0 14px}nav button,.btn{border:0;border-radius:10px;padding:11px 14px;font-weight:650;background:#fff;color:var(--ink);cursor:pointer;white-space:nowrap}
nav button.active,.primary{background:var(--red);color:white}.card{background:white;border:1px solid var(--line);border-radius:14px;padding:15px;margin-bottom:13px;box-shadow:0 1px 2px #00000008}
h2{font-size:17px;margin:0 0 12px}.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}.field{display:flex;flex-direction:column;gap:5px}.full{grid-column:1/-1}
label{font-size:12px;font-weight:650;color:#475467}input,select,textarea{width:100%;padding:11px;border:1px solid #cfd4dc;border-radius:9px;font:inherit;background:white;min-width:0}
textarea{min-height:70px;resize:vertical}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}button:disabled{opacity:.45;cursor:not-allowed}
#map{height:290px;border-radius:11px;overflow:hidden;background:#e8edf2}.stats{display:flex;gap:10px;flex-wrap:wrap;margin-top:10px}.stat{background:#f7f7f8;padding:10px 12px;border-radius:10px;flex:1;min-width:120px}.stat strong{display:block;font-size:19px}
.small,.muted{color:var(--muted);font-size:12px}.item{border-top:1px solid var(--line);padding:11px 0}.item:first-child{border-top:0}.hidden{display:none!important}
@media(max-width:600px){.grid{grid-template-columns:1fr}.full{grid-column:auto}#map{height:255px}main{padding:10px}}
</style></head><body>
<header><h1>Deva</h1><p>Field visits • GPS travel • Expenses • Monthly sales reports</p></header>
<main>
<nav>
<button class="active" data-tab="travel">Travel</button><button data-tab="customer">Customer Visit</button><button data-tab="expenses">Expenses</button><button data-tab="records">Records</button><button data-tab="monthly">Monthly Report</button><button data-tab="settings">Settings</button>
</nav>
<section id="travel" class="tab">
<div class="card"><h2>Travel trip</h2><div class="grid">
<div class="field"><label>Vehicle type</label><select id="vehicle"><option value="bike">Bike / Two-wheeler</option><option value="car">Car</option></select></div>
<div class="field"><label>Rate (₹ per km)</label><input id="rate" type="number" min="0" step=".5" value="6"></div>
<div class="field"><label>Trip status</label><input id="tripStatus" value="Not started" readonly></div>
<div class="field"><label>GPS accuracy</label><input id="accuracy" value="Waiting for GPS" readonly></div>
<div class="field"><label>Start location / place</label><input id="startLocation" placeholder="Optional: enter start place"></div>
<div class="field"><label>End location / place</label><input id="endLocation" placeholder="Optional: enter destination"></div>
<div class="field full"><label>Trip purpose / notes</label><textarea id="tripNotes" placeholder="Customer visit, dealer visit, service support..."></textarea></div>
</div><div class="actions"><button class="btn primary" id="startTrip">Start trip</button><button class="btn primary" id="endTrip" disabled>End trip & save</button><button class="btn" id="locateMe">Show my location</button></div>
<p class="small">GPS needs location permission and an HTTPS connection. Keep the app open during tracking; Android battery settings may pause background GPS.</p></div>
<div class="card"><h2>Live route map</h2><div id="map"></div><div class="stats">
<div class="stat"><span class="small">Distance</span><strong id="distance">0.00 km</strong></div><div class="stat"><span class="small">Estimated allowance</span><strong id="amount">₹0.00</strong></div><div class="stat"><span class="small">GPS points</span><strong id="points">0</strong></div></div></div>
</section>

<section id="customer" class="tab"><div class="card"><h2>Customer attending details</h2>
<form id="customerForm"><div class="grid">
<div class="field"><label>Visit date *</label><input name="visitDate" id="visitDate" type="date" required></div>
<div class="field"><label>Customer name</label><input name="customerName" placeholder="Enter customer name"></div><div class="field"><label>Company name</label><input name="companyName" placeholder="Enter company name"></div>
<div class="field"><label>Location</label><input name="location" placeholder="Town / area"></div><div class="field"><label>District</label><input name="district" placeholder="Enter district"></div>
<div class="field"><label>State</label><input name="state" placeholder="Enter state"></div><div class="field"><label>Contact number</label><input name="contact" type="tel" inputmode="tel" placeholder="Enter contact number"></div>
<div class="field"><label>Designation</label><input name="designation" placeholder="Enter designation"></div><div class="field"><label>Requirement?</label><select name="requirement" id="requirement"><option value="">Select Yes / No</option><option>Yes</option><option>No</option></select></div>
<div class="field full hidden" id="modelsWrap"><label>Required machine model(s) — select one or more</label><select name="models" id="models" multiple size="7"></select><span class="small">Compressor and lighting tower model lists can be edited in Settings.</span></div>
<div class="field"><label>Existing fleet quantity</label><input name="fleetQty" type="number" min="0" step="1" placeholder="Enter quantity"></div><div class="field"><label>Existing fleet model / brand</label><input name="fleetModel" placeholder="Model, brand, capacity"></div>
<div class="field"><label>Next follow-up date (optional)</label><input name="followupDate" type="date"></div><div class="field"><label>Next follow-up time (optional)</label><input name="followupTime" type="time"></div>
<div class="field full"><label>Visit remarks / next action</label><textarea name="remarks" placeholder="Discussion, quotation, demo, competitor details, next action..."></textarea></div>
</div><div class="actions"><button class="btn primary" type="submit">Save customer visit</button><button class="btn" type="reset">Clear form</button></div></form></div></section>

<section id="expenses" class="tab"><div class="card"><h2>Add field expense</h2><form id="expenseForm"><div class="grid">
<div class="field"><label>Expense date</label><input name="date" id="expenseDate" type="date"></div><div class="field"><label>Expense time (optional)</label><input name="time" id="expenseTime" type="time"></div>
<div class="field"><label>Expense category</label><select name="category"><option>Food allowance</option><option>Courier</option><option>Lodging / Hotel</option><option>Local conveyance</option><option>Toll</option><option>Parking</option><option>Fuel</option><option>Other</option></select></div>
<div class="field"><label>Amount (₹)</label><input name="amount" type="number" min="0" step=".01" required placeholder="Enter amount"></div>
<div class="field"><label>Paid to / vendor (optional)</label><input name="vendor" placeholder="Hotel / courier / vendor"></div><div class="field"><label>Bill / receipt number (optional)</label><input name="receipt" placeholder="Receipt or invoice number"></div>
<div class="field full"><label>Description / purpose</label><input name="description" placeholder="e.g. Customer visit lunch, parcel charges, hotel stay"></div>
<div class="field full"><label>Remarks (optional)</label><textarea name="remarks"></textarea></div>
</div><div class="actions"><button class="btn primary" type="submit">Save expense</button><button class="btn" type="reset">Clear form</button></div></form></div>
<div class="card"><h2>Expense summary</h2><div class="stats"><div class="stat"><span class="small">Total expenses</span><strong id="expenseTotal">₹0.00</strong></div><div class="stat"><span class="small">Expense entries</span><strong id="expenseCount">0</strong></div></div></div></section>

<section id="records" class="tab">
<div class="card"><h2>Saved trips</h2><div id="tripRecords" class="muted">No trips saved yet.</div></div>
<div class="card"><h2>Customer visits</h2><div id="customerRecords" class="muted">No customer visits saved yet.</div></div>
<div class="card"><h2>Expenses</h2><div id="expenseRecords" class="muted">No expenses saved yet.</div></div>
<div class="card"><h2>Reports & backup</h2><p class="small">Download CSV files for spreadsheet use or JSON for a complete backup. Data is stored locally in this browser.</p><div class="actions">
<button class="btn primary" id="exportJson">Export all data (JSON)</button><button class="btn" id="exportCsv">Customer visits CSV</button><button class="btn" id="exportTrips">Travel trips CSV</button><button class="btn" id="exportExpenses">Expenses CSV</button><button class="btn" id="clearData">Delete all local data</button></div></div>
</section>


<section id="monthly" class="tab">
<div class="card"><h2>Monthly field sales & expense report</h2>
<div class="grid">
<div class="field"><label>Select report month</label><input id="reportMonth" type="month"></div>
<div class="field"><label>Report scope</label><input value="All trips, customer visits and expenses on this device" readonly></div>
</div>
<div class="actions"><button class="btn primary" id="refreshReport">Generate monthly report</button><button class="btn" id="exportMonthly">Export monthly report (CSV)</button></div>
<p class="small">The report uses visit date, trip start date and expense date. Records without a valid date are excluded from month-specific totals.</p>
</div>
<div class="card"><h2>Monthly overview</h2><div class="stats">
<div class="stat"><span class="small">Customer visits</span><strong id="mVisits">0</strong></div>
<div class="stat"><span class="small">Requirement: Yes</span><strong id="mYes">0</strong></div>
<div class="stat"><span class="small">Requirement: No</span><strong id="mNo">0</strong></div>
<div class="stat"><span class="small">Travel distance</span><strong id="mKm">0.00 km</strong></div>
<div class="stat"><span class="small">Travel allowance</span><strong id="mTravel">₹0.00</strong></div>
<div class="stat"><span class="small">Other expenses</span><strong id="mExpenses">₹0.00</strong></div>
<div class="stat"><span class="small">Total field cost</span><strong id="mTotal">₹0.00</strong></div>
<div class="stat"><span class="small">Trips</span><strong id="mTrips">0</strong></div>
</div></div>
<div class="card"><h2>District-wise customer coverage</h2><div id="mDistricts" class="muted">Generate a report to view results.</div></div>
<div class="card"><h2>Machine enquiry summary</h2><div id="mModels" class="muted">Generate a report to view results.</div></div>
<div class="card"><h2>Expense category summary</h2><div id="mCategories" class="muted">Generate a report to view results.</div></div>
<div class="card"><h2>Monthly visit details</h2><div id="mVisitDetails" class="muted">Generate a report to view results.</div></div>
</section>

<section id="settings" class="tab">
<div class="card"><h2>Travel rates</h2><div class="grid"><div class="field"><label>Bike rate (₹ / km)</label><input id="bikeRate" type="number" min="0" step=".5"></div><div class="field"><label>Car rate (₹ / km)</label><input id="carRate" type="number" min="0" step=".5"></div></div><div class="actions"><button class="btn primary" id="saveRates">Save rates</button></div></div>
<div class="card"><h2>Editable Bobcat Portable Power models</h2><p class="small">Editable starter model lists spanning the requested PA255–PA1400 compressor range and PL40–PL52 lighting tower range. Please verify exact model availability and spelling against your current Bobcat catalogue.</p>
<div class="field"><label>Portable air compressor models (one per line)</label><textarea id="compressorList" rows="9"></textarea></div><div class="field" style="margin-top:10px"><label>Lighting tower models (one per line)</label><textarea id="towerList" rows="7"></textarea></div><div class="actions"><button class="btn primary" id="saveModels">Save model lists</button></div></div>
<div class="card"><h2>App settings & privacy</h2><p class="small">No account or paid subscription is needed. Information stays on this device/browser unless exported. Back up regularly. Map display requires internet. This prototype is not connected to a company server or payroll system.</p></div>
</section>
</main>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
const $=id=>document.getElementById(id),get=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch{return d}},put=(k,v)=>localStorage.setItem(k,JSON.stringify(v));
const defaultCompressors=["PA255","PA315","PA410","PA415","PA475p","PA500","PA575p","PA650","PA750","PA850","PA1000","PA1224p","PA1350p","PA1400","Other / enter model"];
const defaultTowers=Array.from({length:13},(_,i)=>"PL"+(40+i)).concat(["Other / enter model"]);
let trips=get("bf2_trips",[]),visits=get("bf2_visits",[]),expenses=get("bf2_expenses",[]),rates=get("bf2_rates",{bike:6,car:12}),compressors=get("bf2_compressors",defaultCompressors),towers=get("bf2_towers",defaultTowers);
let map,marker,routeLine,watchId=null,routePoints=[],activeTrip=null;
const today=()=>{let d=new Date();return new Date(d.getTime()-d.getTimezoneOffset()*60000).toISOString().slice(0,10)};
const nowTime=()=>new Date().toTimeString().slice(0,5);
function initMap(){map=L.map("map").setView([12.9716,77.5946],6);L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",{maxZoom:19,attribution:'&copy; OpenStreetMap contributors'}).addTo(map);routeLine=L.polyline([],{color:"#d9271c",weight:5}).addTo(map)}
function dist(a,b){let r=6371,rad=x=>x*Math.PI/180,d1=rad(b.lat-a.lat),d2=rad(b.lng-a.lng),x=Math.sin(d1/2)**2+Math.cos(rad(a.lat))*Math.cos(rad(b.lat))*Math.sin(d2/2)**2;return 2*r*Math.asin(Math.sqrt(x))}
function km(){let t=0;for(let i=1;i<routePoints.length;i++)t+=dist(routePoints[i-1],routePoints[i]);return t}
function updateStats(){let d=km();$("distance").textContent=d.toFixed(2)+" km";$("amount").textContent="₹"+(d*(Number($("rate").value)||0)).toFixed(2);$("points").textContent=routePoints.length}
function setRate(){ $("rate").value=rates[$("vehicle").value]??6;updateStats()}
function gpsErr(e){alert("GPS error: "+e.message+". Check location permission and try again.")}
function point(p){let x={lat:p.coords.latitude,lng:p.coords.longitude,time:new Date().toISOString(),accuracy:p.coords.accuracy};if(routePoints.length&&dist(routePoints.at(-1),x)<.008)return;routePoints.push(x);routeLine.setLatLngs(routePoints.map(q=>[q.lat,q.lng]));if(!marker)marker=L.marker([x.lat,x.lng]).addTo(map);else marker.setLatLng([x.lat,x.lng]);map.setView([x.lat,x.lng],Math.max(map.getZoom(),14));$("accuracy").value=Math.round(x.accuracy)+" m";updateStats()}
$("vehicle").onchange=setRate;$("rate").oninput=updateStats;
$("startTrip").onclick=()=>{if(!navigator.geolocation)return alert("GPS is not supported.");if(watchId!==null)return;routePoints=[];routeLine.setLatLngs([]);if(marker){map.removeLayer(marker);marker=null}activeTrip={start:new Date().toISOString(),vehicle:$("vehicle").value,rate:Number($("rate").value)||0,startLocation:$("startLocation").value};$("tripStatus").value="Recording GPS route";$("startTrip").disabled=true;$("endTrip").disabled=false;watchId=navigator.geolocation.watchPosition(point,gpsErr,{enableHighAccuracy:true,maximumAge:3000,timeout:20000})};
$("endTrip").onclick=()=>{if(watchId!==null){navigator.geolocation.clearWatch(watchId);watchId=null}if(!activeTrip)return;Object.assign(activeTrip,{end:new Date().toISOString(),endLocation:$("endLocation").value,notes:$("tripNotes").value,points:routePoints,distanceKm:Number(km().toFixed(3))});activeTrip.rate=Number($("rate").value)||0;activeTrip.allowance=Number((activeTrip.distanceKm*activeTrip.rate).toFixed(2));trips.unshift(activeTrip);put("bf2_trips",trips);activeTrip=null;$("tripStatus").value="Trip saved";$("startTrip").disabled=false;$("endTrip").disabled=true;render()};
$("locateMe").onclick=()=>navigator.geolocation?.getCurrentPosition(p=>{let ll=[p.coords.latitude,p.coords.longitude];map.setView(ll,15);if(!marker)marker=L.marker(ll).addTo(map);else marker.setLatLng(ll);$("accuracy").value=Math.round(p.coords.accuracy)+" m"},gpsErr,{enableHighAccuracy:true});
function populateModels(){let s=$("models");s.innerHTML="";[...compressors,...towers].forEach(m=>{let o=document.createElement("option");o.value=m;o.textContent=m;s.appendChild(o)})}
$("requirement").onchange=()=> $("modelsWrap").classList.toggle("hidden",$("requirement").value!=="Yes");
$("customerForm").onsubmit=e=>{e.preventDefault();let o=Object.fromEntries(new FormData(e.target).entries());o.models=Array.from($("models").selectedOptions).map(x=>x.value);o.createdAt=new Date().toISOString();visits.unshift(o);put("bf2_visits",visits);e.target.reset();$("visitDate").value=today();$("modelsWrap").classList.add("hidden");render();alert("Customer visit saved on this device.")};
$("expenseForm").onsubmit=e=>{e.preventDefault();let o=Object.fromEntries(new FormData(e.target).entries());o.amount=Number(o.amount)||0;o.createdAt=new Date().toISOString();expenses.unshift(o);put("bf2_expenses",expenses);e.target.reset();$("expenseDate").value=today();$("expenseTime").value=nowTime();render();alert("Expense saved on this device.")};
function esc(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function render(){
 $("tripRecords").innerHTML=trips.length?trips.map((t,i)=>`<div class="item"><b>${esc(t.vehicle)} • ${Number(t.distanceKm).toFixed(2)} km • ₹${Number(t.allowance).toFixed(2)}</b><div class="small">${new Date(t.start).toLocaleString()} → ${new Date(t.end).toLocaleString()} | ${esc(t.startLocation)} → ${esc(t.endLocation)}</div><button class="btn" onclick="del('trip',${i})">Delete</button></div>`).join(""):"No trips saved yet.";
 $("customerRecords").innerHTML=visits.length?visits.map((v,i)=>`<div class="item"><b>${esc(v.customerName||"Customer not named")} — ${esc(v.companyName)}</b><div class="small">${esc(v.visitDate)} | ${esc(v.location)}, ${esc(v.district)}, ${esc(v.state)} | ${esc(v.contact)} | ${esc(v.designation)} | Requirement: ${esc(v.requirement)}</div><div class="small">Models: ${esc((v.models||[]).join(", ")||"—")} | Fleet: ${esc(v.fleetQty)} ${esc(v.fleetModel)} | Follow-up: ${esc(v.followupDate)} ${esc(v.followupTime)}</div><div class="small">${esc(v.remarks)}</div><button class="btn" onclick="del('visit',${i})">Delete</button></div>`).join(""):"No customer visits saved yet.";
 $("expenseRecords").innerHTML=expenses.length?expenses.map((v,i)=>`<div class="item"><b>${esc(v.category)} — ₹${Number(v.amount).toFixed(2)}</b><div class="small">${esc(v.date)} ${esc(v.time)} | ${esc(v.vendor)} | ${esc(v.description)} | Receipt: ${esc(v.receipt)}</div><div class="small">${esc(v.remarks)}</div><button class="btn" onclick="del('expense',${i})">Delete</button></div>`).join(""):"No expenses saved yet.";
 $("expenseTotal").textContent="₹"+expenses.reduce((a,x)=>a+(Number(x.amount)||0),0).toFixed(2);$("expenseCount").textContent=expenses.length;
}
window.del=(type,i)=>{if(!confirm("Delete this record?"))return;if(type==="trip"){trips.splice(i,1);put("bf2_trips",trips)}if(type==="visit"){visits.splice(i,1);put("bf2_visits",visits)}if(type==="expense"){expenses.splice(i,1);put("bf2_expenses",expenses)}render()};
function dl(name,data,type){let a=document.createElement("a"),u=URL.createObjectURL(new Blob([data],{type}));a.href=u;a.download=name;a.click();URL.revokeObjectURL(u)}
function csv(rows){if(!rows.length)return "";let keys=[...new Set(rows.flatMap(o=>Object.keys(o)))];return [keys.join(","),...rows.map(o=>keys.map(k=>'"'+String(Array.isArray(o[k])?o[k].join("; "):o[k]??"").replace(/"/g,'""')+'"').join(","))].join("\n")}
$("exportJson").onclick=()=>dl("bobcat-field-backup.json",JSON.stringify({trips,visits,expenses,rates,compressors,towers},null,2),"application/json");
$("exportCsv").onclick=()=>dl("customer-visits.csv",csv(visits),"text/csv");$("exportTrips").onclick=()=>dl("travel-trips.csv",csv(trips.map(({points,...x})=>x)),"text/csv");$("exportExpenses").onclick=()=>dl("field-expenses.csv",csv(expenses),"text/csv");
$("clearData").onclick=()=>{if(confirm("Permanently delete all trips, visits and expenses in this browser?")){trips=[];visits=[];expenses=[];put("bf2_trips",trips);put("bf2_visits",visits);put("bf2_expenses",expenses);render()}};
$("saveRates").onclick=()=>{rates={bike:Number($("bikeRate").value)||0,car:Number($("carRate").value)||0};put("bf2_rates",rates);setRate();alert("Rates saved.")};
$("saveModels").onclick=()=>{compressors=$("compressorList").value.split("\n").map(x=>x.trim()).filter(Boolean);towers=$("towerList").value.split("\n").map(x=>x.trim()).filter(Boolean);put("bf2_compressors",compressors);put("bf2_towers",towers);populateModels();alert("Model lists saved.")};
function load(){ $("bikeRate").value=rates.bike;$("carRate").value=rates.car;$("compressorList").value=compressors.join("\n");$("towerList").value=towers.join("\n");setRate();populateModels();$("visitDate").value=today();$("expenseDate").value=today();$("expenseTime").value=nowTime()}

function monthKey(s){return String(s||"").slice(0,7)}
function money(n){return "₹"+(Number(n)||0).toFixed(2)}
function reportRows(){
 const m=$("reportMonth").value||today().slice(0,7);
 const mv=visits.filter(v=>monthKey(v.visitDate)===m);
 const mt=trips.filter(t=>monthKey(t.start)===m);
 const me=expenses.filter(x=>monthKey(x.date)===m);
 const yes=mv.filter(v=>v.requirement==="Yes").length, no=mv.filter(v=>v.requirement==="No").length;
 const kms=mt.reduce((a,t)=>a+(Number(t.distanceKm)||0),0);
 const travel=mt.reduce((a,t)=>a+(Number(t.allowance)||0),0);
 const exp=me.reduce((a,x)=>a+(Number(x.amount)||0),0);
 const districts={};mv.forEach(v=>{let k=(v.district||"Not specified").trim()||"Not specified";districts[k]=(districts[k]||0)+1});
 const modelCounts={};mv.filter(v=>v.requirement==="Yes").forEach(v=>(v.models||[]).forEach(x=>{modelCounts[x]=(modelCounts[x]||0)+1}));
 const cat={};me.forEach(x=>{let k=x.category||"Other";cat[k]=(cat[k]||0)+(Number(x.amount)||0)});
 return {m,mv,mt,me,yes,no,kms,travel,exp,total:travel+exp,districts,modelCounts,cat};
}
function generateMonthly(){
 const r=reportRows();
 $("mVisits").textContent=r.mv.length;$("mYes").textContent=r.yes;$("mNo").textContent=r.no;
 $("mKm").textContent=r.kms.toFixed(2)+" km";$("mTravel").textContent=money(r.travel);
 $("mExpenses").textContent=money(r.exp);$("mTotal").textContent=money(r.total);$("mTrips").textContent=r.mt.length;
 const renderCounts=o=>Object.keys(o).length?Object.entries(o).sort((a,b)=>b[1]-a[1]).map(([k,v])=>`<div class="item"><b>${esc(k)}</b><span style="float:right">${esc(v)}</span></div>`).join(""):"No records for this month.";
 $("mDistricts").innerHTML=renderCounts(r.districts);
 $("mModels").innerHTML=renderCounts(r.modelCounts);
 $("mCategories").innerHTML=Object.keys(r.cat).length?Object.entries(r.cat).sort((a,b)=>b[1]-a[1]).map(([k,v])=>`<div class="item"><b>${esc(k)}</b><span style="float:right">${money(v)}</span></div>`).join(""):"No expenses for this month.";
 $("mVisitDetails").innerHTML=r.mv.length?r.mv.map(v=>`<div class="item"><b>${esc(v.customerName||"Customer not named")} — ${esc(v.companyName)}</b><div class="small">${esc(v.visitDate)} | ${esc(v.location)}, ${esc(v.district)}, ${esc(v.state)} | Requirement: ${esc(v.requirement)} | Models: ${esc((v.models||[]).join(", ")||"—")}</div></div>`).join(""):"No customer visits for this month.";
 return r;
}
$("refreshReport").onclick=generateMonthly;
$("exportMonthly").onclick=()=>{
 const r=generateMonthly();
 const rows=[
 {section:"Overview",metric:"Month",value:r.m},
 {section:"Overview",metric:"Customer visits",value:r.mv.length},
 {section:"Overview",metric:"Requirement Yes",value:r.yes},
 {section:"Overview",metric:"Requirement No",value:r.no},
 {section:"Overview",metric:"Trips",value:r.mt.length},
 {section:"Overview",metric:"Distance km",value:r.kms.toFixed(2)},
 {section:"Overview",metric:"Travel allowance",value:r.travel.toFixed(2)},
 {section:"Overview",metric:"Other expenses",value:r.exp.toFixed(2)},
 {section:"Overview",metric:"Total field cost",value:r.total.toFixed(2)},
 ...Object.entries(r.districts).map(([k,v])=>({section:"District visits",metric:k,value:v})),
 ...Object.entries(r.modelCounts).map(([k,v])=>({section:"Machine enquiries",metric:k,value:v})),
 ...Object.entries(r.cat).map(([k,v])=>({section:"Expense categories",metric:k,value:v.toFixed(2)}))
 ];
 dl("deva-monthly-report-"+r.m+".csv",csv(rows),"text/csv");
};

$("reportMonth").value=today().slice(0,7);
$("refreshReport").click();
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>{
function monthKey(s){return String(s||"").slice(0,7)}
function money(n){return "₹"+(Number(n)||0).toFixed(2)}
function reportRows(){
 const m=$("reportMonth").value||today().slice(0,7);
 const mv=visits.filter(v=>monthKey(v.visitDate)===m);
 const mt=trips.filter(t=>monthKey(t.start)===m);
 const me=expenses.filter(x=>monthKey(x.date)===m);
 const yes=mv.filter(v=>v.requirement==="Yes").length, no=mv.filter(v=>v.requirement==="No").length;
 const kms=mt.reduce((a,t)=>a+(Number(t.distanceKm)||0),0);
 const travel=mt.reduce((a,t)=>a+(Number(t.allowance)||0),0);
 const exp=me.reduce((a,x)=>a+(Number(x.amount)||0),0);
 const districts={};mv.forEach(v=>{let k=(v.district||"Not specified").trim()||"Not specified";districts[k]=(districts[k]||0)+1});
 const modelCounts={};mv.filter(v=>v.requirement==="Yes").forEach(v=>(v.models||[]).forEach(x=>{modelCounts[x]=(modelCounts[x]||0)+1}));
 const cat={};me.forEach(x=>{let k=x.category||"Other";cat[k]=(cat[k]||0)+(Number(x.amount)||0)});
 return {m,mv,mt,me,yes,no,kms,travel,exp,total:travel+exp,districts,modelCounts,cat};
}
function generateMonthly(){
 const r=reportRows();
 $("mVisits").textContent=r.mv.length;$("mYes").textContent=r.yes;$("mNo").textContent=r.no;
 $("mKm").textContent=r.kms.toFixed(2)+" km";$("mTravel").textContent=money(r.travel);
 $("mExpenses").textContent=money(r.exp);$("mTotal").textContent=money(r.total);$("mTrips").textContent=r.mt.length;
 const renderCounts=o=>Object.keys(o).length?Object.entries(o).sort((a,b)=>b[1]-a[1]).map(([k,v])=>`<div class="item"><b>${esc(k)}</b><span style="float:right">${esc(v)}</span></div>`).join(""):"No records for this month.";
 $("mDistricts").innerHTML=renderCounts(r.districts);
 $("mModels").innerHTML=renderCounts(r.modelCounts);
 $("mCategories").innerHTML=Object.keys(r.cat).length?Object.entries(r.cat).sort((a,b)=>b[1]-a[1]).map(([k,v])=>`<div class="item"><b>${esc(k)}</b><span style="float:right">${money(v)}</span></div>`).join(""):"No expenses for this month.";
 $("mVisitDetails").innerHTML=r.mv.length?r.mv.map(v=>`<div class="item"><b>${esc(v.customerName||"Customer not named")} — ${esc(v.companyName)}</b><div class="small">${esc(v.visitDate)} | ${esc(v.location)}, ${esc(v.district)}, ${esc(v.state)} | Requirement: ${esc(v.requirement)} | Models: ${esc((v.models||[]).join(", ")||"—")}</div></div>`).join(""):"No customer visits for this month.";
 return r;
}
$("refreshReport").onclick=generateMonthly;
$("exportMonthly").onclick=()=>{
 const r=generateMonthly();
 const rows=[
 {section:"Overview",metric:"Month",value:r.m},
 {section:"Overview",metric:"Customer visits",value:r.mv.length},
 {section:"Overview",metric:"Requirement Yes",value:r.yes},
 {section:"Overview",metric:"Requirement No",value:r.no},
 {section:"Overview",metric:"Trips",value:r.mt.length},
 {section:"Overview",metric:"Distance km",value:r.kms.toFixed(2)},
 {section:"Overview",metric:"Travel allowance",value:r.travel.toFixed(2)},
 {section:"Overview",metric:"Other expenses",value:r.exp.toFixed(2)},
 {section:"Overview",metric:"Total field cost",value:r.total.toFixed(2)},
 ...Object.entries(r.districts).map(([k,v])=>({section:"District visits",metric:k,value:v})),
 ...Object.entries(r.modelCounts).map(([k,v])=>({section:"Machine enquiries",metric:k,value:v})),
 ...Object.entries(r.cat).map(([k,v])=>({section:"Expense categories",metric:k,value:v.toFixed(2)}))
 ];
 dl("deva-monthly-report-"+r.m+".csv",csv(rows),"text/csv");
};

$("reportMonth").value=today().slice(0,7);
$("refreshReport").click();
document.querySelectorAll("nav button").forEach(x=>x.classList.toggle("active",x===b));document.querySelectorAll(".tab").forEach(x=>x.classList.toggle("hidden",x.id!==b.dataset.tab));if(b.dataset.tab==="travel")setTimeout(()=>map.invalidateSize(),100)});
initMap();load();render();if("serviceWorker"in navigator&&location.protocol.startsWith("http"))navigator.serviceWorker.register("./sw.js").catch(()=>{});
</script></body></html>
{
  "name": "Deva",
  "short_name": "Deva",
  "start_url": "./",
  "display": "standalone",
  "background_color": "#f4f5f7",
  "theme_color": "#d9271c",
  "description": "Deva field visits, GPS travel, expenses and monthly reports"
} # Deva — Field Visit, Travel & Monthly Reporting App

## Included in this single app
- App name and home-screen name: Deva.
- GPS trip start/end, route map, distance, bike/car travel allowance.
- Editable bike/car rates (defaults ₹6/km and ₹12/km).
- Customer visit form with blank editable fields. Visit date is mandatory; visit time is not collected.
- Optional follow-up date/time.
- Requirement Yes/No, selected Bobcat compressor / lighting tower models, existing fleet and visit remarks.
- Editable starter model lists: compressor range PA255–PA1400 and lighting tower PL40–PL52. Verify exact current catalogue model names.
- Expense entries: food allowance, courier, lodging/hotel, local conveyance, toll, parking, fuel and other.
- Expense date, optional time, amount, vendor, receipt number, description and remarks.
- Monthly report: visit counts, Yes/No requirement, trip count, kilometres, travel allowance, expense total, total field cost, district-wise visits, model enquiry counts, expense category totals and visit details.
- CSV exports for customer visits, trips, expenses and monthly report; full JSON backup.

## Install on Android for free
Upload all files to an HTTPS static host (for example GitHub Pages or Cloudflare Pages), open the HTTPS link in Android Chrome, then choose ⋮ → Install app / Add to Home screen. Allow location access for GPS.

## Important
This is an installable PWA prototype, not a signed APK. GPS tracking works best with the app open; Android may restrict background location. Map tiles require internet. Data stays in the current browser/device; export JSON regularly. No cloud sync, login, payroll integration or company server is included.
