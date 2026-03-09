<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>AURA — Personal Dashboard</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
/* ═══════════════════════════════════════════
   TOKENS
═══════════════════════════════════════════ */
:root {
  --ink:        #0d0d12;
  --ink-2:      #13131a;
  --ink-3:      #1a1a24;
  --ink-4:      #22222f;
  --line:       rgba(255,255,255,0.07);
  --line-bright:rgba(255,255,255,0.13);
  --t1:         rgba(255,255,255,0.95);
  --t2:         rgba(255,255,255,0.55);
  --t3:         rgba(255,255,255,0.28);
  --t4:         rgba(255,255,255,0.12);

  --gold:       #c9a96e;
  --gold-light: #e2c99a;
  --gold-dim:   rgba(201,169,110,0.15);
  --rose:       #d4768a;
  --rose-dim:   rgba(212,118,138,0.15);
  --sage:       #7aaa8a;
  --sage-dim:   rgba(122,170,138,0.15);
  --sky:        #6ba3c8;
  --sky-dim:    rgba(107,163,200,0.15);
  --lavender:   #9b8ec4;
  --lavender-dim:rgba(155,142,196,0.15);
  --coral:      #d4876a;
  --coral-dim:  rgba(212,135,106,0.15);

  --r-xl: 24px;
  --r-lg: 18px;
  --r-md: 12px;
  --r-sm: 8px;

  --serif: 'Cormorant Garamond', Georgia, serif;
  --sans:  'DM Sans', -apple-system, sans-serif;
}

/* ═══════════════════════════════════════════
   RESET & BASE
═══════════════════════════════════════════ */
*, *::before, *::after { box-sizing: border-box; margin:0; padding:0; -webkit-tap-highlight-color:transparent; }
html { height:100%; }
body {
  font-family: var(--sans);
  background: var(--ink);
  color: var(--t1);
  min-height: 100vh;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

/* ambient glow */
body::before {
  content:'';
  position:fixed; inset:0; pointer-events:none; z-index:0;
  background:
    radial-gradient(ellipse 70% 45% at 15% 10%,  rgba(201,169,110,0.07) 0%, transparent 65%),
    radial-gradient(ellipse 55% 55% at 85% 90%,  rgba(212,118,138,0.06) 0%, transparent 65%),
    radial-gradient(ellipse 40% 60% at 55% 45%,  rgba(155,142,196,0.04) 0%, transparent 70%);
}

/* ═══════════════════════════════════════════
   LAYOUT
═══════════════════════════════════════════ */
#app {
  position:relative; z-index:1;
  max-width:430px; margin:0 auto;
  padding-bottom:100px;
  min-height:100vh;
}

/* ═══════════════════════════════════════════
   NAV BAR (bottom tab)
═══════════════════════════════════════════ */
.tab-bar {
  position:fixed; bottom:0; left:50%; transform:translateX(-50%);
  width:100%; max-width:430px;
  background:rgba(13,13,18,0.92);
  border-top:1px solid var(--line);
  backdrop-filter:blur(32px);
  -webkit-backdrop-filter:blur(32px);
  display:flex;
  padding:8px 0 env(safe-area-inset-bottom,12px);
  z-index:90;
}
.tab-btn {
  flex:1;
  display:flex; flex-direction:column; align-items:center; gap:3px;
  padding:6px 4px;
  background:none; border:none; cursor:pointer;
  transition:all .2s;
}
.tab-btn .tab-icon { font-size:20px; transition:transform .2s; }
.tab-btn .tab-label { font-size:9px; font-weight:600; letter-spacing:.6px; text-transform:uppercase; color:var(--t3); transition:color .2s; }
.tab-btn.active .tab-label { color:var(--gold); }
.tab-btn.active .tab-icon { transform:translateY(-2px); }
.tab-btn:active .tab-icon { transform:scale(.85); }

/* ═══════════════════════════════════════════
   PAGES
═══════════════════════════════════════════ */
.page { display:none; animation:pgIn .35s cubic-bezier(.4,0,.2,1); }
.page.active { display:block; }
@keyframes pgIn { from{opacity:0;transform:translateY(10px)} to{opacity:1;transform:translateY(0)} }

/* ═══════════════════════════════════════════
   STATUS BAR & HEADER
═══════════════════════════════════════════ */
.status-bar {
  display:flex; justify-content:space-between; align-items:center;
  padding:14px 24px 0;
  font-size:11px; font-weight:600; color:var(--t3); letter-spacing:.4px;
}
.page-header {
  padding:16px 24px 20px;
  display:flex; justify-content:space-between; align-items:flex-end;
}
.page-header-title { font-family:var(--serif); font-size:34px; font-weight:300; letter-spacing:-.5px; line-height:1; }
.page-header-title span { color:var(--gold); font-style:italic; }
.page-header-sub { font-size:12px; color:var(--t3); margin-top:4px; font-weight:400; }
.header-actions { display:flex; gap:8px; align-items:center; }
.hdr-btn {
  width:36px;height:36px; border-radius:50%;
  border:1px solid var(--line-bright);
  background:rgba(255,255,255,0.04);
  color:var(--t2); font-size:15px;
  display:flex;align-items:center;justify-content:center;
  cursor:pointer; transition:all .2s;
}
.hdr-btn:active { transform:scale(.88); }

/* ═══════════════════════════════════════════
   SECTION LABEL
═══════════════════════════════════════════ */
.sec-label {
  font-size:10px; font-weight:600; letter-spacing:1.2px; text-transform:uppercase;
  color:var(--t3); padding:0 24px 10px;
}

/* ═══════════════════════════════════════════
   CARD
═══════════════════════════════════════════ */
.card {
  background:var(--ink-2);
  border:1px solid var(--line);
  border-radius:var(--r-xl);
  overflow:hidden;
  transition:transform .18s, box-shadow .18s;
}
.card-pad { padding:20px; }
.card-inner { padding:16px 20px; }

/* ═══════════════════════════════════════════
   ▌ HOME PAGE
═══════════════════════════════════════════ */

/* HERO BALANCE CARD */
.hero-card {
  margin:0 16px 14px;
  background:linear-gradient(145deg, #1c1a14 0%, #14121c 50%, #12161c 100%);
  border:1px solid rgba(201,169,110,0.2);
  border-radius:var(--r-xl);
  padding:24px;
  position:relative;
  overflow:hidden;
}
.hero-card::before {
  content:'';
  position:absolute; top:-40px; right:-40px;
  width:180px;height:180px;
  border-radius:50%;
  background:radial-gradient(circle, rgba(201,169,110,0.12) 0%, transparent 70%);
  pointer-events:none;
}
.hero-card::after {
  content:'';
  position:absolute; bottom:-50px; left:-20px;
  width:150px;height:150px;
  border-radius:50%;
  background:radial-gradient(circle, rgba(212,118,138,0.08) 0%, transparent 70%);
  pointer-events:none;
}
.hero-greeting { font-size:12px; color:var(--gold); font-weight:500; letter-spacing:.5px; margin-bottom:6px; }
.hero-balance-label { font-size:11px; color:var(--t3); letter-spacing:.8px; text-transform:uppercase; margin-bottom:4px; }
.hero-balance {
  font-family:var(--serif); font-size:42px; font-weight:300; letter-spacing:-1px; line-height:1;
  color:var(--t1); margin-bottom:20px;
}
.hero-balance .currency { font-size:20px; color:var(--t2); vertical-align:super; margin-right:2px; }
.hero-stats-row { display:flex; gap:0; }
.hero-stat { flex:1; }
.hero-stat + .hero-stat { border-left:1px solid var(--line); padding-left:16px; margin-left:0; }
.hero-stat-label { font-size:10px; color:var(--t3); letter-spacing:.6px; text-transform:uppercase; margin-bottom:3px; }
.hero-stat-val { font-size:15px; font-weight:600; }
.hero-stat-val.income { color:var(--sage); }
.hero-stat-val.expense { color:var(--rose); }

/* QUICK ACTIONS */
.quick-actions {
  display:grid; grid-template-columns:repeat(4,1fr); gap:8px;
  padding:0 16px; margin-bottom:14px;
}
.qa-btn {
  display:flex; flex-direction:column; align-items:center; gap:6px;
  padding:14px 8px;
  background:var(--ink-2);
  border:1px solid var(--line);
  border-radius:var(--r-lg);
  cursor:pointer; transition:all .2s;
}
.qa-btn:active { transform:scale(.93); background:var(--ink-3); }
.qa-icon { font-size:20px; }
.qa-label { font-size:10px; font-weight:500; color:var(--t2); letter-spacing:.3px; text-align:center; }

/* RECENT TX */
.tx-section { padding:0 16px; margin-bottom:14px; }
.tx-header { display:flex; justify-content:space-between; align-items:center; margin-bottom:12px; }
.tx-see-all { font-size:12px; color:var(--gold); font-weight:500; cursor:pointer; }
.tx-list { display:flex; flex-direction:column; gap:1px; background:var(--ink-2); border:1px solid var(--line); border-radius:var(--r-xl); overflow:hidden; }
.tx-item {
  display:flex; align-items:center; gap:14px;
  padding:14px 18px;
  background:var(--ink-2);
  transition:background .15s;
  cursor:pointer;
}
.tx-item:active { background:var(--ink-3); }
.tx-item + .tx-item { border-top:1px solid var(--line); }
.tx-icon-wrap {
  width:40px;height:40px; border-radius:12px;
  display:flex;align-items:center;justify-content:center;
  font-size:18px; flex-shrink:0;
}
.tx-info { flex:1; min-width:0; }
.tx-name { font-size:14px; font-weight:500; color:var(--t1); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.tx-meta { font-size:11px; color:var(--t3); margin-top:1px; }
.tx-amount-col { text-align:right; }
.tx-amount { font-size:15px; font-weight:600; }
.tx-amount.income { color:var(--sage); }
.tx-amount.expense { color:var(--t1); }
.tx-date-sm { font-size:10px; color:var(--t3); margin-top:1px; }

/* DDAY STRIP */
.dday-strip { padding:0 16px; margin-bottom:14px; }
.dday-scroll { display:flex; gap:10px; overflow-x:auto; padding-bottom:4px; }
.dday-scroll::-webkit-scrollbar { display:none; }
.dday-chip {
  flex-shrink:0;
  background:var(--ink-2); border:1px solid var(--line);
  border-radius:var(--r-lg); padding:12px 16px;
  min-width:120px; cursor:pointer; transition:all .2s;
}
.dday-chip:active { transform:scale(.95); }
.dday-chip-label { font-size:11px; color:var(--t3); font-weight:500; margin-bottom:4px; }
.dday-chip-name { font-size:13px; font-weight:600; color:var(--t1); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; margin-bottom:4px; }
.dday-chip-num { font-family:var(--serif); font-size:24px; font-weight:300; line-height:1; }
.dday-chip-num.future { color:var(--gold); }
.dday-chip-num.today { color:var(--sage); }
.dday-chip-num.past { color:var(--t3); }
.dday-chip-add {
  flex-shrink:0; min-width:80px;
  background:transparent; border:1px dashed rgba(201,169,110,0.3);
  border-radius:var(--r-lg); padding:12px 16px;
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;
  cursor:pointer; transition:all .2s;
}
.dday-chip-add:active { background:var(--gold-dim); }
.dday-chip-add-icon { font-size:20px; color:var(--gold); }
.dday-chip-add-text { font-size:10px; color:var(--gold); font-weight:500; }

/* ═══════════════════════════════════════════
   ▌ CALENDAR PAGE
═══════════════════════════════════════════ */
.cal-wrap { padding:0 16px 16px; }
.cal-card { background:var(--ink-2); border:1px solid var(--line); border-radius:var(--r-xl); padding:18px; }
.cal-nav-row { display:flex; align-items:center; justify-content:space-between; margin-bottom:20px; }
.cal-month-title { font-family:var(--serif); font-size:22px; font-weight:300; letter-spacing:-.3px; }
.cal-nav-btns { display:flex; gap:6px; }
.cal-nav-btn {
  width:32px;height:32px; border-radius:50%;
  border:1px solid var(--line-bright); background:rgba(255,255,255,0.03);
  color:var(--t1); font-size:16px;
  display:flex;align-items:center;justify-content:center;
  cursor:pointer; transition:all .2s;
}
.cal-nav-btn:active { transform:scale(.85); }
.cal-today-btn {
  padding:6px 12px; border-radius:20px;
  border:1px solid rgba(201,169,110,0.3); background:var(--gold-dim);
  color:var(--gold); font-size:11px; font-weight:600; font-family:var(--sans);
  cursor:pointer; transition:all .2s; letter-spacing:.3px;
}

.cal-grid { display:grid; grid-template-columns:repeat(7,1fr); gap:3px; }
.cal-dow { text-align:center; font-size:10px; font-weight:600; letter-spacing:.5px; color:var(--t3); padding:0 0 10px; }
.cal-dow:first-child { color:rgba(212,118,138,.6); }
.cal-dow:last-child  { color:rgba(107,163,200,.6); }

.cal-cell {
  aspect-ratio:1; display:flex;align-items:center;justify-content:center;
  border-radius:50%; font-size:12px; font-weight:500; cursor:pointer;
  position:relative; transition:all .15s; color:var(--t1);
  flex-direction:column; gap:1px;
}
.cal-cell:hover:not(.empty) { background:var(--ink-4); }
.cal-cell:active:not(.empty) { transform:scale(.82); }
.cal-cell.empty { cursor:default; }
.cal-cell.other-m { color:var(--t4); }
.cal-cell.today { background:var(--gold); color:#1a1408 !important; font-weight:700; box-shadow:0 0 14px rgba(201,169,110,0.4); }
.cal-cell.has-ev::after {
  content:''; position:absolute; bottom:4px;
  width:3px;height:3px; border-radius:50%;
  background:var(--rose);
}
.cal-cell.today.has-ev::after { background:rgba(0,0,0,0.4); }
.cal-cell.sun { color:rgba(212,118,138,.7); }
.cal-cell.sun.today { color:#1a1408 !important; }
.cal-cell.sat { color:rgba(107,163,200,.7); }
.cal-cell.sat.today { color:#1a1408 !important; }

.cal-event-preview {
  margin-top:14px; padding-top:14px;
  border-top:1px solid var(--line);
}
.cal-event-preview-title { font-size:11px; color:var(--t3); letter-spacing:.6px; text-transform:uppercase; margin-bottom:10px; }
.cal-ev-pill {
  display:flex;align-items:center;gap:10px;
  padding:10px 12px; background:var(--ink-3); border-radius:var(--r-md);
  margin-bottom:6px; cursor:pointer; transition:all .2s;
}
.cal-ev-pill:active { transform:scale(.97); }
.cal-ev-dot { width:8px;height:8px; border-radius:50%; flex-shrink:0; }
.cal-ev-text { flex:1; font-size:13px; font-weight:500; }
.cal-ev-del { background:none;border:none;color:var(--t3);cursor:pointer;font-size:15px;padding:0 2px;transition:color .2s; }
.cal-ev-del:hover { color:var(--rose); }

/* ═══════════════════════════════════════════
   ▌ FINANCE PAGE
═══════════════════════════════════════════ */
.fin-wrap { padding:0 16px 16px; }

/* budget overview */
.budget-hero {
  background:linear-gradient(145deg, #1c1a14, #14121c);
  border:1px solid rgba(201,169,110,0.2);
  border-radius:var(--r-xl); padding:22px; margin-bottom:14px;
  position:relative;overflow:hidden;
}
.budget-hero::before {
  content:'';position:absolute;top:-30px;right:-30px;
  width:130px;height:130px;border-radius:50%;
  background:radial-gradient(circle,rgba(201,169,110,0.1),transparent 70%);
}
.bh-row { display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:16px; }
.bh-left { }
.bh-label { font-size:10px;color:var(--gold);letter-spacing:.8px;text-transform:uppercase;margin-bottom:4px; }
.bh-amount { font-family:var(--serif);font-size:36px;font-weight:300;letter-spacing:-1px;line-height:1; }
.bh-goal { font-size:12px;color:var(--t3);margin-top:3px; }
.bh-ring-area { }
.bh-pct { font-family:var(--serif);font-size:28px;font-weight:300;color:var(--gold);text-align:right;line-height:1; }
.bh-pct-label { font-size:10px;color:var(--t3);text-align:right;letter-spacing:.4px; }

.budget-bar-wrap { background:rgba(255,255,255,.07);border-radius:100px;height:6px;overflow:hidden; margin-bottom:14px; }
.budget-bar-fill { height:100%;border-radius:100px;transition:width .7s cubic-bezier(.34,1.4,.64,1); }
.budget-bar-fill.ok    { background:linear-gradient(90deg,var(--gold),var(--gold-light)); box-shadow:0 0 8px rgba(201,169,110,.4); }
.budget-bar-fill.warn  { background:linear-gradient(90deg,var(--coral),#e8a060); box-shadow:0 0 8px rgba(212,135,106,.4); }
.budget-bar-fill.over  { background:linear-gradient(90deg,var(--rose),#e06080); box-shadow:0 0 8px rgba(212,118,138,.4); }

.bh-stats { display:flex;gap:0; }
.bh-stat { flex:1;text-align:center; }
.bh-stat + .bh-stat { border-left:1px solid var(--line); }
.bh-stat-v { font-size:15px;font-weight:600;margin-bottom:2px; }
.bh-stat-v.inc { color:var(--sage); }
.bh-stat-v.exp { color:var(--rose); }
.bh-stat-v.plan{ color:var(--sky); }
.bh-stat-l { font-size:10px;color:var(--t3);letter-spacing:.4px; }

/* category tabs */
.cat-tabs { display:flex;gap:6px;overflow-x:auto;padding-bottom:4px;margin-bottom:14px; }
.cat-tabs::-webkit-scrollbar { display:none; }
.cat-tab {
  flex-shrink:0; padding:7px 14px; border-radius:20px;
  border:1px solid var(--line); background:transparent;
  color:var(--t3); font-size:12px;font-weight:500;font-family:var(--sans);
  cursor:pointer; transition:all .2s; white-space:nowrap;
}
.cat-tab.active { background:var(--gold-dim);border-color:rgba(201,169,110,.4);color:var(--gold); }
.cat-tab:active { transform:scale(.93); }

/* add tx form */
.add-tx-card {
  background:var(--ink-2); border:1px solid var(--line);
  border-radius:var(--r-xl); padding:18px; margin-bottom:14px;
}
.add-tx-type-row { display:flex;gap:6px;margin-bottom:14px; }
.tx-type-btn {
  flex:1; padding:9px; border-radius:var(--r-md);
  border:1px solid var(--line); background:transparent;
  font-size:12px;font-weight:600;font-family:var(--sans);
  cursor:pointer;transition:all .2s;color:var(--t3);
}
.tx-type-btn.income.active  { background:var(--sage-dim);border-color:rgba(122,170,138,.4);color:var(--sage); }
.tx-type-btn.expense.active { background:var(--rose-dim);border-color:rgba(212,118,138,.4);color:var(--rose); }
.tx-type-btn.planned.active { background:var(--sky-dim);border-color:rgba(107,163,200,.4);color:var(--sky); }
.tx-type-btn:active { transform:scale(.95); }

.form-row { display:flex;gap:8px;margin-bottom:8px; }
.form-input {
  flex:1; padding:12px 14px;
  background:rgba(255,255,255,.05);
  border:1px solid var(--line-bright);
  border-radius:var(--r-md); color:var(--t1);
  font-size:14px;font-family:var(--sans);
  outline:none; transition:border-color .2s;
}
.form-input::placeholder { color:var(--t3); }
.form-input:focus { border-color:rgba(201,169,110,.5); }
.form-select {
  padding:12px 14px;
  background:rgba(255,255,255,.05);
  border:1px solid var(--line-bright);
  border-radius:var(--r-md); color:var(--t1);
  font-size:13px;font-family:var(--sans);
  outline:none; cursor:pointer;
  -webkit-appearance:none; appearance:none;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6' viewBox='0 0 10 6'%3E%3Cpath d='M1 1l4 4 4-4' stroke='rgba(255,255,255,0.3)' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
  background-repeat:no-repeat; background-position:right 12px center;
  padding-right:32px;
}
.form-select option { background:var(--ink-3); }

.form-submit {
  width:100%; padding:14px;
  background:linear-gradient(135deg, var(--gold), #d4a855);
  border:none;border-radius:var(--r-md);
  color:#1a1408;font-size:14px;font-weight:700;
  font-family:var(--sans);cursor:pointer;
  transition:all .2s;letter-spacing:.3px;
  box-shadow:0 4px 16px rgba(201,169,110,.25);
}
.form-submit:active { transform:scale(.97); }

/* transaction list */
.tx-full-list { background:var(--ink-2);border:1px solid var(--line);border-radius:var(--r-xl);overflow:hidden; }
.tx-month-group { }
.tx-month-header {
  padding:12px 18px 8px;
  font-size:10px;font-weight:600;letter-spacing:.8px;text-transform:uppercase;
  color:var(--t3); border-bottom:1px solid var(--line);
  background:rgba(255,255,255,.015);
}
.tx-row {
  display:flex;align-items:center;gap:12px;
  padding:13px 18px;
  border-bottom:1px solid var(--line);
  cursor:pointer;transition:background .15s;
}
.tx-row:last-child { border-bottom:none; }
.tx-row:active { background:var(--ink-3); }
.tx-row-icon { width:38px;height:38px;border-radius:11px;display:flex;align-items:center;justify-content:center;font-size:17px;flex-shrink:0; }
.tx-row-body { flex:1;min-width:0; }
.tx-row-name { font-size:13px;font-weight:500;color:var(--t1);white-space:nowrap;overflow:hidden;text-overflow:ellipsis; }
.tx-row-cat  { font-size:11px;color:var(--t3);margin-top:1px; }
.tx-row-right { text-align:right; }
.tx-row-amt { font-size:14px;font-weight:600; }
.tx-row-amt.income  { color:var(--sage); }
.tx-row-amt.expense { color:var(--t1); }
.tx-row-amt.planned { color:var(--sky); }
.tx-row-date { font-size:10px;color:var(--t3);margin-top:1px; }
.tx-del-btn { background:none;border:none;color:var(--t4);cursor:pointer;font-size:16px;padding:4px;transition:color .2s;flex-shrink:0; }
.tx-del-btn:hover { color:var(--rose); }

.empty-tx { padding:40px;text-align:center;color:var(--t3);font-size:13px; }

/* cat breakdown */
.cat-breakdown { margin-bottom:14px; }
.cat-breakdown-card { background:var(--ink-2);border:1px solid var(--line);border-radius:var(--r-xl);padding:18px; }
.cat-breakdown-title { font-size:11px;font-weight:600;letter-spacing:.8px;text-transform:uppercase;color:var(--t3);margin-bottom:14px; }
.cat-bar-item { margin-bottom:12px; }
.cat-bar-row { display:flex;justify-content:space-between;align-items:center;margin-bottom:5px; }
.cat-bar-name { font-size:13px;font-weight:500;display:flex;align-items:center;gap:6px; }
.cat-bar-amt  { font-size:12px;color:var(--t2); }
.cat-bar-track { background:rgba(255,255,255,.06);height:4px;border-radius:100px;overflow:hidden; }
.cat-bar-fill  { height:100%;border-radius:100px;transition:width .6s cubic-bezier(.34,1.4,.64,1); }

/* ═══════════════════════════════════════════
   ▌ TODO PAGE
═══════════════════════════════════════════ */
.todo-wrap { padding:0 16px 16px; }

.todo-summary {
  display:grid;grid-template-columns:repeat(3,1fr);gap:8px;
  margin-bottom:14px;
}
.todo-sum-card {
  background:var(--ink-2);border:1px solid var(--line);
  border-radius:var(--r-lg);padding:14px;text-align:center;
}
.todo-sum-num { font-family:var(--serif);font-size:28px;font-weight:300;line-height:1;margin-bottom:2px; }
.todo-sum-label { font-size:10px;color:var(--t3);letter-spacing:.4px; }

.todo-add-card {
  background:var(--ink-2);border:1px solid var(--line);
  border-radius:var(--r-xl);padding:16px;margin-bottom:14px;
}
.todo-add-row { display:flex;gap:8px; }
.todo-input {
  flex:1;padding:12px 14px;
  background:rgba(255,255,255,.05);border:1px solid var(--line-bright);
  border-radius:var(--r-md);color:var(--t1);
  font-size:14px;font-family:var(--sans);outline:none;
  transition:border-color .2s;
}
.todo-input::placeholder { color:var(--t3); }
.todo-input:focus { border-color:rgba(201,169,110,.5); }
.todo-add-pri { padding:0 2px; }
.todo-pri-select {
  padding:12px;
  background:rgba(255,255,255,.05);border:1px solid var(--line-bright);
  border-radius:var(--r-md);color:var(--t2);
  font-size:13px;font-family:var(--sans);outline:none;cursor:pointer;
  -webkit-appearance:none;
}
.todo-add-btn {
  width:44px;height:44px;border-radius:var(--r-md);
  background:linear-gradient(135deg,var(--gold),#d4a855);
  border:none;color:#1a1408;font-size:24px;
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;transition:all .2s;flex-shrink:0;
  box-shadow:0 4px 12px rgba(201,169,110,.3);
}
.todo-add-btn:active { transform:scale(.9); }

.todo-filter-row { display:flex;gap:6px;margin-bottom:12px; }
.todo-filter-btn {
  padding:6px 14px;border-radius:20px;
  border:1px solid var(--line);background:transparent;
  color:var(--t3);font-size:11px;font-weight:600;font-family:var(--sans);
  cursor:pointer;transition:all .2s;letter-spacing:.3px;
}
.todo-filter-btn.active { background:var(--gold-dim);border-color:rgba(201,169,110,.4);color:var(--gold); }

.todo-list-card {
  background:var(--ink-2);border:1px solid var(--line);
  border-radius:var(--r-xl);overflow:hidden;
}
.todo-item {
  display:flex;align-items:center;gap:12px;
  padding:14px 16px;border-bottom:1px solid var(--line);
  transition:all .2s;animation:slideIn .25s ease;
}
.todo-item:last-child { border-bottom:none; }
.todo-item.done { opacity:.45; }
.todo-item.done .todo-item-text { text-decoration:line-through; color:var(--t3); }
@keyframes slideIn { from{opacity:0;transform:translateY(-6px)} to{opacity:1;transform:translateY(0)} }

.todo-check-btn {
  width:24px;height:24px;border-radius:50%;
  border:2px solid var(--line-bright);background:transparent;
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;flex-shrink:0;transition:all .2s;color:#fff;font-size:12px;
}
.todo-item.done .todo-check-btn { background:var(--sage);border-color:var(--sage);box-shadow:0 0 8px rgba(122,170,138,.4); }
.todo-item-body { flex:1;min-width:0; }
.todo-item-text { font-size:14px;font-weight:400;color:var(--t1);line-height:1.4; }
.todo-item-meta { font-size:10px;color:var(--t3);margin-top:2px; }
.todo-pri-badge {
  font-size:9px;font-weight:700;padding:2px 7px;
  border-radius:20px;letter-spacing:.4px;text-transform:uppercase;flex-shrink:0;
}
.pri-high   { background:rgba(212,118,138,.2);color:var(--rose); }
.pri-medium { background:rgba(201,169,110,.2);color:var(--gold); }
.pri-low    { background:rgba(122,170,138,.2);color:var(--sage); }
.todo-del-btn { background:none;border:none;color:var(--t4);cursor:pointer;font-size:15px;padding:2px;transition:color .2s;flex-shrink:0; }
.todo-del-btn:hover { color:var(--rose); }
.empty-todo { padding:40px;text-align:center;color:var(--t3);font-size:13px; }

/* ═══════════════════════════════════════════
   ▌ NOTES PAGE
═══════════════════════════════════════════ */
.notes-wrap { padding:0 16px 16px; }
.notes-grid { display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px; }
.note-card {
  background:var(--ink-2);border:1px solid var(--line);
  border-radius:var(--r-lg);padding:14px;
  cursor:pointer;transition:all .2s;min-height:110px;
  position:relative;overflow:hidden;
}
.note-card:active { transform:scale(.96); }
.note-card-accent { position:absolute;top:0;left:0;right:0;height:3px; }
.note-title { font-size:13px;font-weight:600;color:var(--t1);margin-bottom:6px;margin-top:8px; }
.note-preview { font-size:11px;color:var(--t3);line-height:1.6;display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden; }
.note-date { font-size:10px;color:var(--t4);margin-top:8px; }
.note-add-card {
  border:1px dashed rgba(201,169,110,.25);background:transparent;
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;
}
.note-add-icon { font-size:24px;color:var(--gold); }
.note-add-text { font-size:11px;color:var(--gold);font-weight:500; }

.memo-full-card {
  background:var(--ink-2);border:1px solid var(--line);
  border-radius:var(--r-xl);overflow:hidden;
}
.memo-full-header {
  padding:16px 18px;border-bottom:1px solid var(--line);
  display:flex;justify-content:space-between;align-items:center;
}
.memo-full-title { font-size:13px;font-weight:600;color:var(--t2); }
.memo-saved-badge { font-size:11px;color:var(--sage);opacity:0;transition:opacity .3s; }
.memo-saved-badge.show { opacity:1; }
.memo-full-area {
  width:100%;min-height:200px;padding:16px 18px;
  background:transparent;border:none;
  color:var(--t1);font-size:14px;font-family:var(--sans);
  line-height:1.7;resize:none;outline:none;
}
.memo-full-area::placeholder { color:var(--t3); }
.memo-full-footer {
  padding:10px 18px;border-top:1px solid var(--line);
  display:flex;justify-content:space-between;
  font-size:11px;color:var(--t3);
}

/* ═══════════════════════════════════════════
   MODALS
═══════════════════════════════════════════ */
.overlay {
  position:fixed;inset:0;z-index:100;
  background:rgba(0,0,0,.7);
  backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);
  display:flex;align-items:flex-end;justify-content:center;
  opacity:0;pointer-events:none;transition:opacity .3s;
}
.overlay.open { opacity:1;pointer-events:all; }
.sheet {
  width:100%;max-width:430px;
  background:rgba(19,19,26,.97);
  border:1px solid var(--line-bright);
  border-radius:28px 28px 0 0;
  padding:12px 22px max(env(safe-area-inset-bottom,20px),20px);
  transform:translateY(110%);
  transition:transform .4s cubic-bezier(.32,1.1,.64,1);
  max-height:88vh;overflow-y:auto;
}
.sheet::-webkit-scrollbar { display:none; }
.overlay.open .sheet { transform:translateY(0); }
.sheet-handle { width:36px;height:4px;background:var(--line-bright);border-radius:100px;margin:0 auto 20px; }
.sheet-title { font-family:var(--serif);font-size:24px;font-weight:300;margin-bottom:16px;letter-spacing:-.3px; }
.sheet-close {
  float:right;width:30px;height:30px;border-radius:50%;
  background:rgba(255,255,255,.08);border:none;
  color:var(--t2);font-size:16px;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  transition:all .2s;margin-top:-2px;
}
.sheet-close:active { transform:scale(.85); }
.sheet-input {
  width:100%;padding:13px 16px;
  background:rgba(255,255,255,.06);border:1px solid var(--line-bright);
  border-radius:var(--r-md);color:var(--t1);
  font-size:15px;font-family:var(--sans);outline:none;
  transition:border-color .2s;margin-bottom:10px;
}
.sheet-input::placeholder { color:var(--t3); }
.sheet-input:focus { border-color:rgba(201,169,110,.6); }
.sheet-label { font-size:11px;color:var(--t3);letter-spacing:.5px;margin-bottom:6px;margin-top:4px; }
.sheet-btn {
  width:100%;padding:15px;border-radius:var(--r-md);
  border:none;font-size:15px;font-weight:700;font-family:var(--sans);
  cursor:pointer;transition:all .2s;letter-spacing:.3px;margin-top:6px;
}
.sheet-btn.gold { background:linear-gradient(135deg,var(--gold),#d4a855);color:#1a1408;box-shadow:0 4px 16px rgba(201,169,110,.3); }
.sheet-btn.gold:active { transform:scale(.97); }
.sheet-btn.danger { background:rgba(212,118,138,.15);color:var(--rose);border:1px solid rgba(212,118,138,.3); }
.sheet-divider { height:1px;background:var(--line);margin:14px 0; }

.event-pill {
  display:flex;align-items:center;gap:10px;
  padding:12px 14px;background:rgba(255,255,255,.04);
  border-radius:var(--r-md);margin-bottom:6px;
  animation:slideIn .2s ease;
}
.event-pill-text { flex:1;font-size:14px;font-weight:500; }
.event-pill-del { background:none;border:none;color:var(--t3);cursor:pointer;font-size:16px;transition:color .2s; }
.event-pill-del:hover { color:var(--rose); }

/* note editor */
.note-editor-overlay { align-items:stretch; }
.note-editor-sheet { max-height:100vh;height:100%;border-radius:0;padding-top:env(safe-area-inset-top,20px); }
.note-editor-header { display:flex;align-items:center;gap:12px;margin-bottom:14px; }
.note-editor-title-input {
  flex:1;background:none;border:none;
  color:var(--t1);font-family:var(--serif);font-size:26px;
  font-weight:300;outline:none;letter-spacing:-.3px;
}
.note-editor-title-input::placeholder { color:var(--t3); }
.note-editor-body {
  width:100%;flex:1;min-height:60vh;background:none;border:none;
  color:var(--t1);font-size:15px;font-family:var(--sans);
  line-height:1.75;resize:none;outline:none;
}
.note-editor-body::placeholder { color:var(--t3); }
.note-color-row { display:flex;gap:8px;margin-bottom:16px; }
.note-color-swatch {
  width:24px;height:24px;border-radius:50%;cursor:pointer;
  border:2px solid transparent;transition:all .2s;
}
.note-color-swatch.sel { border-color:rgba(255,255,255,.5);transform:scale(1.15); }

/* ═══════════════════════════════════════════
   TOAST
═══════════════════════════════════════════ */
.toast {
  position:fixed;bottom:100px;left:50%;transform:translateX(-50%) translateY(20px);
  background:rgba(22,22,30,.95);border:1px solid var(--line-bright);
  border-radius:100px;padding:10px 20px;
  font-size:13px;font-weight:500;color:var(--t1);
  backdrop-filter:blur(20px);z-index:200;
  opacity:0;transition:all .3s;pointer-events:none;white-space:nowrap;
}
.toast.show { opacity:1;transform:translateX(-50%) translateY(0); }

/* ═══════════════════════════════════════════
   UTILITIES
═══════════════════════════════════════════ */
.no-select { user-select:none;-webkit-user-select:none; }
.gold-text { color:var(--gold); }
</style>
</head>
<body>
<div id="app" class="no-select">

  <!-- ════════ HOME ════════ -->
  <div class="page active" id="page-home">
    <div class="status-bar">
      <span id="statusTime">9:41</span>
      <span style="font-size:13px">▌▌▌▌▌ WiFi</span>
    </div>
    <div class="page-header">
      <div>
        <div class="page-header-title">안녕하세요, <span>My Space</span></div>
        <div class="page-header-sub" id="homeDate"></div>
      </div>
      <div class="header-actions">
        <button class="hdr-btn" onclick="showToast('🔔 알림 없음')">🔔</button>
      </div>
    </div>

    <!-- HERO -->
    <div class="hero-card" id="heroCard">
      <div class="hero-greeting">이번 달 재정 요약</div>
      <div class="hero-balance-label">총 잔액</div>
      <div class="hero-balance"><span class="currency">₩</span><span id="heroBalance">0</span></div>
      <div class="hero-stats-row">
        <div class="hero-stat">
          <div class="hero-stat-label">수입</div>
          <div class="hero-stat-val income" id="heroIncome">₩0</div>
        </div>
        <div class="hero-stat" style="padding-left:16px">
          <div class="hero-stat-label">지출</div>
          <div class="hero-stat-val expense" id="heroExpense">₩0</div>
        </div>
        <div class="hero-stat" style="padding-left:16px">
          <div class="hero-stat-label">예정</div>
          <div class="hero-stat-val" style="color:var(--sky)" id="heroPlanned">₩0</div>
        </div>
      </div>
    </div>

    <!-- QUICK ACTIONS -->
    <div class="quick-actions">
      <button class="qa-btn" onclick="openPage('page-finance'); setTimeout(()=>document.getElementById('txTypeExpense').click(),100)">
        <span class="qa-icon">💸</span><span class="qa-label">지출</span>
      </button>
      <button class="qa-btn" onclick="openPage('page-finance'); setTimeout(()=>document.getElementById('txTypeIncome').click(),100)">
        <span class="qa-icon">💰</span><span class="qa-label">수입</span>
      </button>
      <button class="qa-btn" onclick="openPage('page-todo')">
        <span class="qa-icon">✅</span><span class="qa-label">할 일</span>
      </button>
      <button class="qa-btn" onclick="openPage('page-cal')">
        <span class="qa-icon">📅</span><span class="qa-label">캘린더</span>
      </button>
    </div>

    <!-- DDAY STRIP -->
    <div class="dday-strip">
      <div class="sec-label">D-DAY</div>
      <div class="dday-scroll" id="ddayStrip"></div>
    </div>

    <!-- RECENT TX -->
    <div class="tx-section">
      <div class="tx-header">
        <div class="sec-label" style="padding:0;margin:0">최근 거래</div>
        <span class="tx-see-all" onclick="openPage('page-finance')">전체 보기 ›</span>
      </div>
      <div class="tx-list" id="recentTxList"></div>
    </div>
  </div>

  <!-- ════════ CALENDAR ════════ -->
  <div class="page" id="page-cal">
    <div class="status-bar"><span id="statusTime2"></span><span style="font-size:13px">▌▌▌▌▌</span></div>
    <div class="page-header">
      <div>
        <div class="page-header-title">캘린<span>더</span></div>
        <div class="page-header-sub" id="calPageSub"></div>
      </div>
      <div class="header-actions">
        <button class="hdr-btn" onclick="goCalToday()">오늘</button>
      </div>
    </div>
    <div class="cal-wrap">
      <div class="cal-card">
        <div class="cal-nav-row">
          <div class="cal-month-title" id="calMonthTitle"></div>
          <div class="cal-nav-btns">
            <button class="cal-nav-btn" onclick="calMove(-1)">‹</button>
            <button class="cal-nav-btn" onclick="calMove(1)">›</button>
          </div>
        </div>
        <div class="cal-grid" id="calGrid"></div>
        <div class="cal-event-preview" id="calEventPreview" style="display:none">
          <div class="cal-event-preview-title" id="calEventPreviewTitle"></div>
          <div id="calEventPreviewList"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- ════════ FINANCE ════════ -->
  <div class="page" id="page-finance">
    <div class="status-bar"><span></span><span style="font-size:13px">▌▌▌▌▌</span></div>
    <div class="page-header">
      <div>
        <div class="page-header-title">결혼 <span>예산</span></div>
        <div class="page-header-sub">Wedding Budget Tracker</div>
      </div>
      <div class="header-actions">
        <button class="hdr-btn" onclick="openBudgetGoalSheet()">⚙️</button>
      </div>
    </div>
    <div class="fin-wrap">

      <!-- BUDGET HERO -->
      <div class="budget-hero">
        <div class="bh-row">
          <div class="bh-left">
            <div class="bh-label">총 지출</div>
            <div class="bh-amount" id="bhAmount">₩0</div>
            <div class="bh-goal" id="bhGoal">예산 목표 ₩0</div>
          </div>
          <div class="bh-ring-area">
            <div class="bh-pct" id="bhPct">0%</div>
            <div class="bh-pct-label">사용률</div>
          </div>
        </div>
        <div class="budget-bar-wrap">
          <div class="budget-bar-fill ok" id="budgetBar" style="width:0%"></div>
        </div>
        <div class="bh-stats">
          <div class="bh-stat"><div class="bh-stat-v inc" id="bhInc">₩0</div><div class="bh-stat-l">수입</div></div>
          <div class="bh-stat"><div class="bh-stat-v exp" id="bhExp">₩0</div><div class="bh-stat-l">지출</div></div>
          <div class="bh-stat"><div class="bh-stat-v plan" id="bhPlan">₩0</div><div class="bh-stat-l">예정</div></div>
        </div>
      </div>

      <!-- CAT BREAKDOWN -->
      <div class="cat-breakdown">
        <div class="sec-label">카테고리별 지출</div>
        <div class="cat-breakdown-card">
          <div id="catBreakdownList"></div>
        </div>
      </div>

      <!-- ADD TX -->
      <div class="sec-label">내역 추가</div>
      <div class="add-tx-card">
        <div class="add-tx-type-row">
          <button class="tx-type-btn income" id="txTypeIncome" onclick="setTxType('income')">💚 수입</button>
          <button class="tx-type-btn expense active" id="txTypeExpense" onclick="setTxType('expense')">🔴 지출</button>
          <button class="tx-type-btn planned" id="txTypePlanned" onclick="setTxType('planned')">🔵 예정</button>
        </div>
        <div class="form-row">
          <input class="form-input" id="txName" placeholder="항목명" maxlength="25">
          <input class="form-input" id="txAmount" type="number" placeholder="금액" style="max-width:130px">
        </div>
        <div class="form-row">
          <select class="form-select form-input" id="txCat" style="flex:1">
            <option value="venue">🏛 예식장</option>
            <option value="dress">👗 드레스/예복</option>
            <option value="photo">📸 스튜디오/촬영</option>
            <option value="food">🍽 음식/케이터링</option>
            <option value="flower">💐 꽃/장식</option>
            <option value="honeymoon">✈️ 신혼여행</option>
            <option value="ring">💍 예물/예단</option>
            <option value="makeup">💄 헤어/메이크업</option>
            <option value="invitation">💌 청첩장</option>
            <option value="hall">🏠 신혼집</option>
            <option value="etc">📦 기타</option>
          </select>
          <input class="form-input" id="txDate" type="date" style="max-width:140px">
        </div>
        <button class="form-submit" onclick="addTransaction()">+ 내역 추가</button>
      </div>

      <!-- CAT FILTER + TX LIST -->
      <div class="sec-label">거래 내역</div>
      <div class="cat-tabs" id="finCatTabs"></div>
      <div class="tx-full-list" id="txFullList"></div>
    </div>
  </div>

  <!-- ════════ TODO ════════ -->
  <div class="page" id="page-todo">
    <div class="status-bar"><span></span><span style="font-size:13px">▌▌▌▌▌</span></div>
    <div class="page-header">
      <div>
        <div class="page-header-title">할 일 <span>목록</span></div>
        <div class="page-header-sub">Task Manager</div>
      </div>
      <div class="header-actions">
        <button class="hdr-btn" onclick="clearDoneTodos()" title="완료 삭제">🗑</button>
      </div>
    </div>
    <div class="todo-wrap">
      <div class="todo-summary">
        <div class="todo-sum-card">
          <div class="todo-sum-num" id="todoTotal" style="color:var(--t1)">0</div>
          <div class="todo-sum-label">전체</div>
        </div>
        <div class="todo-sum-card">
          <div class="todo-sum-num" id="todoPending" style="color:var(--gold)">0</div>
          <div class="todo-sum-label">진행 중</div>
        </div>
        <div class="todo-sum-card">
          <div class="todo-sum-num" id="todoDone" style="color:var(--sage)">0</div>
          <div class="todo-sum-label">완료</div>
        </div>
      </div>

      <div class="todo-add-card">
        <div class="todo-add-row">
          <input class="todo-input" id="todoInput" placeholder="새 할 일 입력..." maxlength="60">
          <div class="todo-add-pri">
            <select class="todo-pri-select" id="todoPriSel">
              <option value="high">🔴</option>
              <option value="medium" selected>🟡</option>
              <option value="low">🟢</option>
            </select>
          </div>
          <button class="todo-add-btn" onclick="addTodo()">+</button>
        </div>
      </div>

      <div class="todo-filter-row">
        <button class="todo-filter-btn active" onclick="setTodoFilter('all',this)">전체</button>
        <button class="todo-filter-btn" onclick="setTodoFilter('pending',this)">진행 중</button>
        <button class="todo-filter-btn" onclick="setTodoFilter('done',this)">완료</button>
        <button class="todo-filter-btn" onclick="setTodoFilter('high',this)">🔴 중요</button>
      </div>

      <div class="todo-list-card" id="todoListCard"></div>
    </div>
  </div>

  <!-- ════════ NOTES ════════ -->
  <div class="page" id="page-notes">
    <div class="status-bar"><span></span><span style="font-size:13px">▌▌▌▌▌</span></div>
    <div class="page-header">
      <div>
        <div class="page-header-title">메모 <span>&amp; 노트</span></div>
        <div class="page-header-sub">Quick Notes</div>
      </div>
    </div>
    <div class="notes-wrap">
      <div class="sec-label">노트</div>
      <div class="notes-grid" id="notesGrid"></div>
      <div class="sec-label">빠른 메모</div>
      <div class="memo-full-card">
        <div class="memo-full-header">
          <span class="memo-full-title">📝 즉석 메모</span>
          <span class="memo-saved-badge" id="memoSavedBadge">저장됨 ✓</span>
        </div>
        <textarea class="memo-full-area" id="memoArea" placeholder="무엇이든 자유롭게 적어보세요..." maxlength="2000"></textarea>
        <div class="memo-full-footer">
          <span id="memoCount">0 / 2000</span>
          <span id="memoWordCount">0 단어</span>
        </div>
      </div>
    </div>
  </div>

  <!-- ════════ TAB BAR ════════ -->
  <nav class="tab-bar">
    <button class="tab-btn active" id="tab-home" onclick="openPage('page-home')">
      <span class="tab-icon">🏠</span><span class="tab-label">홈</span>
    </button>
    <button class="tab-btn" id="tab-cal" onclick="openPage('page-cal')">
      <span class="tab-icon">📅</span><span class="tab-label">캘린더</span>
    </button>
    <button class="tab-btn" id="tab-finance" onclick="openPage('page-finance')">
      <span class="tab-icon">💍</span><span class="tab-label">예산</span>
    </button>
    <button class="tab-btn" id="tab-todo" onclick="openPage('page-todo')">
      <span class="tab-icon">✅</span><span class="tab-label">할 일</span>
    </button>
    <button class="tab-btn" id="tab-notes" onclick="openPage('page-notes')">
      <span class="tab-icon">📝</span><span class="tab-label">메모</span>
    </button>
  </nav>
</div>

<!-- ════════ MODALS ════════ -->

<!-- CALENDAR EVENT MODAL -->
<div class="overlay" id="calOverlay">
  <div class="sheet">
    <div class="sheet-handle"></div>
    <button class="sheet-close" onclick="closeOverlay('calOverlay')">✕</button>
    <div class="sheet-title" id="calSheetTitle">일정</div>
    <div id="calSheetDateLabel" style="font-size:12px;color:var(--t3);margin-bottom:14px;"></div>
    <div id="calSheetEventList" style="margin-bottom:12px;"></div>
    <input class="sheet-input" id="calEventInput" placeholder="새 일정 추가..." maxlength="50">
    <button class="sheet-btn gold" onclick="addCalEvent()">일정 추가</button>
  </div>
</div>

<!-- BUDGET GOAL MODAL -->
<div class="overlay" id="budgetGoalOverlay">
  <div class="sheet">
    <div class="sheet-handle"></div>
    <button class="sheet-close" onclick="closeOverlay('budgetGoalOverlay')">✕</button>
    <div class="sheet-title">예산 목표 설정</div>
    <div class="sheet-label">총 결혼 예산 (₩)</div>
    <input class="sheet-input" id="budgetGoalInput" type="number" placeholder="예: 30000000">
    <button class="sheet-btn gold" onclick="saveBudgetGoal()">저장하기</button>
  </div>
</div>

<!-- DDAY MODAL -->
<div class="overlay" id="ddayOverlay">
  <div class="sheet">
    <div class="sheet-handle"></div>
    <button class="sheet-close" onclick="closeOverlay('ddayOverlay')">✕</button>
    <div class="sheet-title">D-Day 추가</div>
    <div class="sheet-label">이벤트 이름</div>
    <input class="sheet-input" id="ddayNameInput" placeholder="예: 결혼식 당일" maxlength="20">
    <div class="sheet-label">날짜</div>
    <input class="sheet-input" id="ddayDateInput" type="date">
    <button class="sheet-btn gold" onclick="addDday()">추가하기</button>
    <div class="sheet-divider"></div>
    <div id="ddaySheetList" style="max-height:200px;overflow-y:auto;"></div>
  </div>
</div>

<!-- NOTE EDITOR -->
<div class="overlay note-editor-overlay" id="noteOverlay">
  <div class="sheet note-editor-sheet">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;">
      <div class="note-color-row" id="noteColorRow"></div>
      <div style="display:flex;gap:8px;">
        <button class="sheet-close" onclick="saveNote()">저장</button>
        <button class="sheet-close" onclick="deleteNote()" style="background:var(--rose-dim);color:var(--rose);">삭제</button>
        <button class="sheet-close" onclick="closeOverlay('noteOverlay')">✕</button>
      </div>
    </div>
    <div class="note-editor-header">
      <input class="note-editor-title-input" id="noteEditorTitle" placeholder="제목 없음" maxlength="40">
    </div>
    <textarea class="note-editor-body" id="noteEditorBody" placeholder="내용을 입력하세요..."></textarea>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
/* ════════════════════════════════════════
   STATE
════════════════════════════════════════ */
const DEFAULTS = {
  todos:[],
  transactions:[],
  budgetGoal:0,
  calEvents:{},
  ddays:[],
  memo:'',
  notes:[],
  finCatFilter:'all',
  todoFilter:'all'
};
let S = {};

function ls(){
  try{ S = {...DEFAULTS,...JSON.parse(localStorage.getItem('aura_v2')||'{}')}; }
  catch(e){ S = {...DEFAULTS}; }
  // ensure arrays
  ['todos','transactions','ddays','notes'].forEach(k=>{ if(!Array.isArray(S[k])) S[k]=[]; });
  if(typeof S.calEvents!=='object') S.calEvents={};
}
function ss(){ localStorage.setItem('aura_v2',JSON.stringify(S)); }

/* ════════════════════════════════════════
   ROUTING
════════════════════════════════════════ */
function openPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  const tabId = 'tab-' + id.replace('page-','');
  const tb = document.getElementById(tabId);
  if(tb) tb.classList.add('active');
  if(id==='page-home') renderHome();
  if(id==='page-cal') renderCal();
  if(id==='page-finance') renderFinance();
  if(id==='page-todo') renderTodo();
  if(id==='page-notes') renderNotes();
}

/* ════════════════════════════════════════
   STATUS + DATE
════════════════════════════════════════ */
function updateClock(){
  const t = new Date();
  const ts = t.getHours()+':'+String(t.getMinutes()).padStart(2,'0');
  document.querySelectorAll('#statusTime,#statusTime2').forEach(el=>{ if(el)el.textContent=ts; });
}
setInterval(updateClock,10000); updateClock();

function fmtDate(d){
  const days=['일','월','화','수','목','금','토'];
  return `${d.getFullYear()}년 ${d.getMonth()+1}월 ${d.getDate()}일 ${days[d.getDay()]}요일`;
}
function fmtDateShort(d){
  return `${d.getMonth()+1}/${d.getDate()}`;
}
function todayStr(){
  const d=new Date();
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
}
function won(n){ return '₩'+Math.abs(n).toLocaleString(); }

/* ════════════════════════════════════════
   HOME
════════════════════════════════════════ */
function renderHome(){
  document.getElementById('homeDate').textContent = fmtDate(new Date());

  // balance
  const thisMonth = new Date().getMonth();
  const thisYear  = new Date().getFullYear();
  const monthTx = S.transactions.filter(t=>{
    const d = new Date(t.date);
    return d.getMonth()===thisMonth && d.getFullYear()===thisYear;
  });
  const income  = monthTx.filter(t=>t.type==='income').reduce((a,b)=>a+b.amount,0);
  const expense = monthTx.filter(t=>t.type==='expense').reduce((a,b)=>a+b.amount,0);
  const planned = monthTx.filter(t=>t.type==='planned').reduce((a,b)=>a+b.amount,0);
  const balance = income - expense;

  document.getElementById('heroBalance').textContent = balance.toLocaleString();
  document.getElementById('heroIncome').textContent  = won(income);
  document.getElementById('heroExpense').textContent = won(expense);
  document.getElementById('heroPlanned').textContent = won(planned);

  // recent tx
  const recent = [...S.transactions].sort((a,b)=>new Date(b.date)-new Date(a.date)).slice(0,5);
  const rl = document.getElementById('recentTxList');
  if(recent.length===0){
    rl.innerHTML='<div class="empty-tx">거래 내역이 없습니다</div>';
  } else {
    rl.innerHTML = recent.map(t=>`
      <div class="tx-item">
        <div class="tx-icon-wrap" style="background:${catColor(t.cat).dim}">${catEmoji(t.cat)}</div>
        <div class="tx-info">
          <div class="tx-name">${esc(t.name)}</div>
          <div class="tx-meta">${catLabel(t.cat)} · ${t.date}</div>
        </div>
        <div class="tx-amount-col">
          <div class="tx-amount ${t.type}">${t.type==='income'?'+':t.type==='planned'?'예':'−'}${won(t.amount)}</div>
          <div class="tx-date-sm">${fmtDateShort(new Date(t.date))}</div>
        </div>
      </div>`).join('');
  }

  // dday
  renderDdayStrip();
}

function renderDdayStrip(){
  const strip = document.getElementById('ddayStrip');
  const sorted = [...S.ddays].sort((a,b)=>Math.abs(ddayCalc(a.date))-Math.abs(ddayCalc(b.date)));
  let html = sorted.map(dd=>{
    const d = ddayCalc(dd.date);
    let cls = d>0?'future':d<0?'past':'today';
    let txt = d===0?'D-Day':d>0?`D-${d}`:`D+${Math.abs(d)}`;
    return `<div class="dday-chip" onclick="openOverlay('ddayOverlay')">
      <div class="dday-chip-label">${dd.date}</div>
      <div class="dday-chip-name">${esc(dd.name)}</div>
      <div class="dday-chip-num ${cls}">${txt}</div>
    </div>`;
  }).join('');
  html += `<button class="dday-chip-add" onclick="openOverlay('ddayOverlay')">
    <span class="dday-chip-add-icon">+</span>
    <span class="dday-chip-add-text">추가</span>
  </button>`;
  strip.innerHTML = html;
}

/* ════════════════════════════════════════
   CALENDAR
════════════════════════════════════════ */
let calY, calM;
function initCal(){ const n=new Date(); calY=n.getFullYear(); calM=n.getMonth(); }
function goCalToday(){ initCal(); renderCal(); }
function calMove(d){ calM+=d; if(calM>11){calM=0;calY++;} if(calM<0){calM=11;calY--;} renderCal(); }

const MON=['1월','2월','3월','4월','5월','6월','7월','8월','9월','10월','11월','12월'];
const DOW=['일','월','화','수','목','금','토'];

function renderCal(){
  const n=new Date(); const today=todayStr();
  document.getElementById('calMonthTitle').textContent=`${calY}년 ${MON[calM]}`;
  document.getElementById('calPageSub').textContent=fmtDate(n);

  const grid=document.getElementById('calGrid');
  grid.innerHTML='';
  DOW.forEach((d,i)=>{
    const el=document.createElement('div');
    el.className='cal-dow';
    el.textContent=d;
    grid.appendChild(el);
  });

  const firstDay=new Date(calY,calM,1).getDay();
  const dim=new Date(calY,calM+1,0).getDate();
  const prevDim=new Date(calY,calM,0).getDate();

  for(let i=0;i<firstDay;i++){
    const el=document.createElement('div');
    el.className='cal-cell other-m';
    el.textContent=prevDim-firstDay+1+i;
    grid.appendChild(el);
  }
  for(let d=1;d<=dim;d++){
    const ds=`${calY}-${String(calM+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    const dow=new Date(calY,calM,d).getDay();
    const el=document.createElement('div');
    let cls='cal-cell';
    if(ds===today) cls+=' today';
    if(dow===0) cls+=' sun';
    if(dow===6) cls+=' sat';
    const evs=S.calEvents[ds]||[];
    if(evs.length>0) cls+=' has-ev';
    el.className=cls;
    el.textContent=d;
    el.onclick=()=>openCalSheet(ds,d);
    grid.appendChild(el);
  }
  const total=firstDay+dim;
  const rem=(7-(total%7))%7;
  for(let d=1;d<=rem;d++){
    const el=document.createElement('div');
    el.className='cal-cell other-m';
    el.textContent=d;
    grid.appendChild(el);
  }

  // preview: show today's events if any
  const todayEvs=S.calEvents[today]||[];
  const prev=document.getElementById('calEventPreview');
  if(todayEvs.length>0){
    prev.style.display='block';
    document.getElementById('calEventPreviewTitle').textContent=`오늘의 일정 (${todayEvs.length})`;
    document.getElementById('calEventPreviewList').innerHTML=todayEvs.map((ev,i)=>`
      <div class="cal-ev-pill">
        <div class="cal-ev-dot" style="background:var(--gold)"></div>
        <span class="cal-ev-text">${esc(ev)}</span>
        <button class="cal-ev-del" onclick="quickDelCalEv('${today}',${i})">✕</button>
      </div>`).join('');
  } else { prev.style.display='none'; }
}

function quickDelCalEv(ds,i){
  S.calEvents[ds].splice(i,1);
  if(!S.calEvents[ds].length) delete S.calEvents[ds];
  ss(); renderCal();
}

let _calSheetDate='';
function openCalSheet(ds,d){
  _calSheetDate=ds;
  const [y,m,dy]=ds.split('-');
  document.getElementById('calSheetTitle').textContent=`${y}년 ${m}월 ${dy}일`;
  document.getElementById('calSheetDateLabel').textContent=DOW[new Date(+y,+m-1,+dy).getDay()]+'요일';
  document.getElementById('calEventInput').value='';
  renderCalSheetList();
  openOverlay('calOverlay');
}
function renderCalSheetList(){
  const evs=S.calEvents[_calSheetDate]||[];
  const el=document.getElementById('calSheetEventList');
  if(!evs.length){ el.innerHTML='<div style="font-size:13px;color:var(--t3);padding:8px 0">등록된 일정이 없습니다</div>'; return; }
  el.innerHTML=evs.map((ev,i)=>`
    <div class="event-pill">
      <span class="event-pill-text">📌 ${esc(ev)}</span>
      <button class="event-pill-del" onclick="delCalEvent(${i})">✕</button>
    </div>`).join('');
}
function addCalEvent(){
  const v=document.getElementById('calEventInput').value.trim();
  if(!v) return;
  if(!S.calEvents[_calSheetDate]) S.calEvents[_calSheetDate]=[];
  S.calEvents[_calSheetDate].push(v);
  document.getElementById('calEventInput').value='';
  ss(); renderCalSheetList(); renderCal();
}
function delCalEvent(i){
  S.calEvents[_calSheetDate].splice(i,1);
  if(!S.calEvents[_calSheetDate].length) delete S.calEvents[_calSheetDate];
  ss(); renderCalSheetList(); renderCal();
}
document.getElementById('calEventInput').addEventListener('keydown',e=>{ if(e.key==='Enter') addCalEvent(); });

/* ════════════════════════════════════════
   FINANCE
════════════════════════════════════════ */
const CATS = {
  venue:     {label:'예식장',    emoji:'🏛', color:'--gold'},
  dress:     {label:'드레스/예복',emoji:'👗', color:'--rose'},
  photo:     {label:'촬영',      emoji:'📸', color:'--sky'},
  food:      {label:'음식',      emoji:'🍽', color:'--coral'},
  flower:    {label:'꽃/장식',   emoji:'💐', color:'--sage'},
  honeymoon: {label:'신혼여행',  emoji:'✈️', color:'--lavender'},
  ring:      {label:'예물/예단', emoji:'💍', color:'--gold'},
  makeup:    {label:'헤어/메이크업',emoji:'💄',color:'--rose'},
  invitation:{label:'청첩장',   emoji:'💌', color:'--sky'},
  hall:      {label:'신혼집',   emoji:'🏠', color:'--sage'},
  etc:       {label:'기타',     emoji:'📦', color:'--t2'},
};

function catLabel(c){ return CATS[c]?.label||c; }
function catEmoji(c){ return CATS[c]?.emoji||'📦'; }
function catColor(c){ 
  const map={
    '--gold':{dim:'rgba(201,169,110,.15)',solid:'var(--gold)'},
    '--rose':{dim:'rgba(212,118,138,.15)',solid:'var(--rose)'},
    '--sky': {dim:'rgba(107,163,200,.15)',solid:'var(--sky)'},
    '--coral':{dim:'rgba(212,135,106,.15)',solid:'var(--coral)'},
    '--sage':{dim:'rgba(122,170,138,.15)',solid:'var(--sage)'},
    '--lavender':{dim:'rgba(155,142,196,.15)',solid:'var(--lavender)'},
    '--t2': {dim:'rgba(255,255,255,.08)',solid:'var(--t2)'},
  };
  return map[CATS[c]?.color]||map['--t2'];
}

let _txType = 'expense';
function setTxType(t){
  _txType=t;
  ['income','expense','planned'].forEach(tp=>{
    document.getElementById('txType'+tp.charAt(0).toUpperCase()+tp.slice(1)).classList.toggle('active',tp===t);
  });
}

function addTransaction(){
  const name=document.getElementById('txName').value.trim();
  const amt=parseInt(document.getElementById('txAmount').value);
  const cat=document.getElementById('txCat').value;
  let date=document.getElementById('txDate').value;
  if(!date) date=todayStr();
  if(!name||!amt||amt<=0){ showToast('❗ 항목명과 금액을 입력하세요'); return; }
  S.transactions.push({id:Date.now(),name,amount:amt,type:_txType,cat,date});
  document.getElementById('txName').value='';
  document.getElementById('txAmount').value='';
  ss(); renderFinance(); showToast('✅ 내역이 추가되었습니다');
}

function delTransaction(id){
  S.transactions=S.transactions.filter(t=>t.id!==id);
  ss(); renderFinance();
}

let _finCat='all';
function renderFinance(){
  const all=S.transactions;
  const expense=all.filter(t=>t.type==='expense').reduce((a,b)=>a+b.amount,0);
  const income =all.filter(t=>t.type==='income').reduce((a,b)=>a+b.amount,0);
  const planned=all.filter(t=>t.type==='planned').reduce((a,b)=>a+b.amount,0);
  const goal=S.budgetGoal||0;
  const pct=goal>0?Math.min((expense/goal)*100,100):0;

  document.getElementById('bhAmount').textContent=won(expense);
  document.getElementById('bhGoal').textContent=`예산 목표 ${won(goal)}`;
  document.getElementById('bhPct').textContent=`${Math.round(pct)}%`;
  document.getElementById('bhInc').textContent=won(income);
  document.getElementById('bhExp').textContent=won(expense);
  document.getElementById('bhPlan').textContent=won(planned);

  const bar=document.getElementById('budgetBar');
  bar.style.width=pct+'%';
  bar.className='budget-bar-fill '+(pct>=90?'over':pct>=70?'warn':'ok');

  // cat breakdown
  const catTotals={};
  all.filter(t=>t.type==='expense').forEach(t=>{
    catTotals[t.cat]=(catTotals[t.cat]||0)+t.amount;
  });
  const maxCat=Math.max(...Object.values(catTotals),1);
  const cbList=document.getElementById('catBreakdownList');
  const sorted=Object.entries(catTotals).sort((a,b)=>b[1]-a[1]);
  if(!sorted.length){
    cbList.innerHTML='<div class="empty-tx">지출 내역을 추가하세요</div>';
  } else {
    cbList.innerHTML=sorted.map(([cat,amt])=>`
      <div class="cat-bar-item">
        <div class="cat-bar-row">
          <div class="cat-bar-name">${catEmoji(cat)} ${catLabel(cat)}</div>
          <div class="cat-bar-amt">${won(amt)}</div>
        </div>
        <div class="cat-bar-track">
          <div class="cat-bar-fill" style="width:${(amt/maxCat*100).toFixed(1)}%;background:${catColor(cat).solid}"></div>
        </div>
      </div>`).join('');
  }

  // cat filter tabs
  const tabs=document.getElementById('finCatTabs');
  const catSet=['all',...new Set(all.map(t=>t.cat))];
  tabs.innerHTML=catSet.map(c=>`
    <button class="cat-tab ${c===_finCat?'active':''}" onclick="setFinCat('${c}')">${c==='all'?'전체':catEmoji(c)+' '+catLabel(c)}</button>`).join('');

  // tx list
  let filtered = _finCat==='all'?all:all.filter(t=>t.cat===_finCat);
  filtered=[...filtered].sort((a,b)=>new Date(b.date)-new Date(a.date));
  const list=document.getElementById('txFullList');
  if(!filtered.length){
    list.innerHTML='<div class="empty-tx">내역이 없습니다</div>';
  } else {
    list.innerHTML=filtered.map(t=>`
      <div class="tx-row">
        <div class="tx-row-icon" style="background:${catColor(t.cat).dim}">${catEmoji(t.cat)}</div>
        <div class="tx-row-body">
          <div class="tx-row-name">${esc(t.name)}</div>
          <div class="tx-row-cat">${catLabel(t.cat)} · ${typeLabel(t.type)}</div>
        </div>
        <div class="tx-row-right">
          <div class="tx-row-amt ${t.type}">${t.type==='income'?'+':t.type==='planned'?'예':'−'}${won(t.amount)}</div>
          <div class="tx-row-date">${t.date}</div>
        </div>
        <button class="tx-del-btn" onclick="delTransaction(${t.id})">✕</button>
      </div>`).join('');
  }
}
function typeLabel(t){ return t==='income'?'수입':t==='expense'?'지출':'예정'; }
function setFinCat(c){ _finCat=c; renderFinance(); }

function openBudgetGoalSheet(){
  document.getElementById('budgetGoalInput').value=S.budgetGoal||'';
  openOverlay('budgetGoalOverlay');
}
function saveBudgetGoal(){
  const v=parseInt(document.getElementById('budgetGoalInput').value);
  if(v>0){ S.budgetGoal=v; ss(); renderFinance(); closeOverlay('budgetGoalOverlay'); showToast('💰 예산 목표가 저장되었습니다'); }
}

/* ════════════════════════════════════════
   TODO
════════════════════════════════════════ */
let _todoFilter='all';
function setTodoFilter(f,btn){
  _todoFilter=f;
  document.querySelectorAll('.todo-filter-btn').forEach(b=>b.classList.remove('active'));
  if(btn) btn.classList.add('active');
  renderTodo();
}

function addTodo(){
  const v=document.getElementById('todoInput').value.trim();
  if(!v) return;
  const pri=document.getElementById('todoPriSel').value;
  S.todos.unshift({id:Date.now(),text:v,done:false,priority:pri,created:todayStr()});
  document.getElementById('todoInput').value='';
  ss(); renderTodo();
}

function toggleTodo(id){
  const t=S.todos.find(t=>t.id===id);
  if(t) t.done=!t.done;
  ss(); renderTodo();
}

function delTodo(id){
  S.todos=S.todos.filter(t=>t.id!==id);
  ss(); renderTodo();
}

function clearDoneTodos(){
  const count=S.todos.filter(t=>t.done).length;
  S.todos=S.todos.filter(t=>!t.done);
  ss(); renderTodo();
  if(count>0) showToast(`🗑 완료된 ${count}개 항목 삭제됨`);
}

function renderTodo(){
  const total=S.todos.length;
  const done=S.todos.filter(t=>t.done).length;
  document.getElementById('todoTotal').textContent=total;
  document.getElementById('todoPending').textContent=total-done;
  document.getElementById('todoDone').textContent=done;

  let filtered=S.todos;
  if(_todoFilter==='pending') filtered=S.todos.filter(t=>!t.done);
  else if(_todoFilter==='done') filtered=S.todos.filter(t=>t.done);
  else if(_todoFilter==='high') filtered=S.todos.filter(t=>t.priority==='high');

  const card=document.getElementById('todoListCard');
  if(!filtered.length){
    card.innerHTML='<div class="empty-todo">할 일이 없습니다 ✨</div>';
    return;
  }
  card.innerHTML=filtered.map(t=>`
    <div class="todo-item ${t.done?'done':''}">
      <button class="todo-check-btn" onclick="toggleTodo(${t.id})">${t.done?'✓':''}</button>
      <div class="todo-item-body">
        <div class="todo-item-text">${esc(t.text)}</div>
        <div class="todo-item-meta">${t.created||''}</div>
      </div>
      <span class="todo-pri-badge pri-${t.priority||'medium'}">${t.priority==='high'?'높음':t.priority==='low'?'낮음':'보통'}</span>
      <button class="todo-del-btn" onclick="delTodo(${t.id})">✕</button>
    </div>`).join('');
}
document.getElementById('todoInput').addEventListener('keydown',e=>{ if(e.key==='Enter') addTodo(); });

/* ════════════════════════════════════════
   DDAY
════════════════════════════════════════ */
function ddayCalc(ds){
  const t=new Date(ds); t.setHours(0,0,0,0);
  const n=new Date(); n.setHours(0,0,0,0);
  return Math.round((t-n)/86400000);
}
function addDday(){
  const name=document.getElementById('ddayNameInput').value.trim();
  const date=document.getElementById('ddayDateInput').value;
  if(!name||!date){ showToast('❗ 이름과 날짜를 입력하세요'); return; }
  S.ddays.push({id:Date.now(),name,date});
  document.getElementById('ddayNameInput').value='';
  document.getElementById('ddayDateInput').value='';
  ss(); renderDdaySheetList(); renderDdayStrip();
  showToast('📅 D-Day가 추가되었습니다');
}
function delDday(id){
  S.ddays=S.ddays.filter(d=>d.id!==id);
  ss(); renderDdaySheetList(); renderDdayStrip();
}
function renderDdaySheetList(){
  const el=document.getElementById('ddaySheetList');
  if(!S.ddays.length){ el.innerHTML='<div style="font-size:13px;color:var(--t3);text-align:center;padding:12px">D-Day 이벤트가 없습니다</div>'; return; }
  el.innerHTML=S.ddays.map(dd=>{
    const d=ddayCalc(dd.date);
    const txt=d===0?'D-Day':d>0?`D-${d}`:`D+${Math.abs(d)}`;
    return `<div class="event-pill">
      <span class="event-pill-text">${esc(dd.name)} <span style="color:var(--gold);font-weight:600">${txt}</span></span>
      <button class="event-pill-del" onclick="delDday(${dd.id})">✕</button>
    </div>`;
  }).join('');
}
document.getElementById('ddayOverlay').addEventListener('click',e=>{
  if(e.target===document.getElementById('ddayOverlay')) closeOverlay('ddayOverlay');
});

/* ════════════════════════════════════════
   NOTES
════════════════════════════════════════ */
const NOTE_COLORS=['#c9a96e','#d4768a','#7aaa8a','#6ba3c8','#9b8ec4','#d4876a'];
let _editNoteId=null;
let _noteColor=NOTE_COLORS[0];

function renderNotes(){
  const grid=document.getElementById('notesGrid');
  let html=S.notes.map(n=>`
    <div class="note-card" onclick="openNoteEditor(${n.id})">
      <div class="note-card-accent" style="background:${n.color||NOTE_COLORS[0]}"></div>
      <div class="note-title">${esc(n.title||'제목 없음')}</div>
      <div class="note-preview">${esc(n.body||'')}</div>
      <div class="note-date">${n.updated||''}</div>
    </div>`).join('');
  html+=`<div class="note-card note-add-card" onclick="openNoteEditor(null)">
    <div class="note-add-icon">✏️</div>
    <div class="note-add-text">새 노트</div>
  </div>`;
  grid.innerHTML=html;
}

function openNoteEditor(id){
  if(id===null){
    _editNoteId=null; _noteColor=NOTE_COLORS[0];
    document.getElementById('noteEditorTitle').value='';
    document.getElementById('noteEditorBody').value='';
  } else {
    const n=S.notes.find(n=>n.id===id);
    if(!n) return;
    _editNoteId=id; _noteColor=n.color||NOTE_COLORS[0];
    document.getElementById('noteEditorTitle').value=n.title||'';
    document.getElementById('noteEditorBody').value=n.body||'';
  }
  renderNoteColorRow();
  openOverlay('noteOverlay');
}

function renderNoteColorRow(){
  document.getElementById('noteColorRow').innerHTML=NOTE_COLORS.map(c=>`
    <div class="note-color-swatch ${c===_noteColor?'sel':''}" style="background:${c}" onclick="setNoteColor('${c}')"></div>`).join('');
}
function setNoteColor(c){ _noteColor=c; renderNoteColorRow(); }

function saveNote(){
  const title=document.getElementById('noteEditorTitle').value.trim();
  const body=document.getElementById('noteEditorBody').value.trim();
  if(!title&&!body){ closeOverlay('noteOverlay'); return; }
  const now=todayStr();
  if(_editNoteId){
    const n=S.notes.find(n=>n.id===_editNoteId);
    if(n){ n.title=title;n.body=body;n.color=_noteColor;n.updated=now; }
  } else {
    S.notes.unshift({id:Date.now(),title,body,color:_noteColor,created:now,updated:now});
  }
  ss(); closeOverlay('noteOverlay'); renderNotes(); showToast('📝 저장되었습니다');
}

function deleteNote(){
  if(_editNoteId){
    S.notes=S.notes.filter(n=>n.id!==_editNoteId);
    ss(); closeOverlay('noteOverlay'); renderNotes(); showToast('🗑 삭제되었습니다');
  } else { closeOverlay('noteOverlay'); }
}

/* MEMO */
function initMemo(){
  const area=document.getElementById('memoArea');
  area.value=S.memo||'';
  updateMemoCount();
  let timer;
  area.addEventListener('input',()=>{
    S.memo=area.value; updateMemoCount();
    clearTimeout(timer);
    timer=setTimeout(()=>{
      ss();
      const b=document.getElementById('memoSavedBadge');
      b.classList.add('show');
      setTimeout(()=>b.classList.remove('show'),1800);
    },500);
  });
}
function updateMemoCount(){
  const v=document.getElementById('memoArea').value;
  document.getElementById('memoCount').textContent=`${v.length} / 2000`;
  document.getElementById('memoWordCount').textContent=`${v.trim().split(/\s+/).filter(Boolean).length} 단어`;
}

/* ════════════════════════════════════════
   MODAL HELPERS
════════════════════════════════════════ */
function openOverlay(id){
  document.getElementById(id).classList.add('open');
  if(id==='ddayOverlay') renderDdaySheetList();
}
function closeOverlay(id){ document.getElementById(id).classList.remove('open'); }

document.querySelectorAll('.overlay').forEach(el=>{
  el.addEventListener('click',e=>{ if(e.target===el) closeOverlay(el.id); });
});

/* ════════════════════════════════════════
   TOAST
════════════════════════════════════════ */
let toastTimer;
function showToast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg; t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer=setTimeout(()=>t.classList.remove('show'),2200);
}

/* ════════════════════════════════════════
   UTILS
════════════════════════════════════════ */
function esc(s){ return String(s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;'); }

/* ════════════════════════════════════════
   INIT
════════════════════════════════════════ */
ls();
initCal();

// set today's date as default for tx
document.getElementById('txDate').value=todayStr();

renderHome();
renderFinance();
renderTodo();
initMemo();

// page-specific renders called on tab switch already
</script>
</body>
</html>
