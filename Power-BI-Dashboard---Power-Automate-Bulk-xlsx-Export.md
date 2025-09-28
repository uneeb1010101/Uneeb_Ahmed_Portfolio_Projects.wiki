<h2>Power BI Data Export Flow</h2>
<p>
This project connected <b>Power BI</b> with <b>Power Automate</b> to make it easier for Orion 
to export filtered datasets directly into Excel files with one click.
</p>

<h3>How It Works</h3>
<ul>
  <li>A Power Automate button is embedded into Power BI reports</li>
  <li>When clicked, the flow runs and executes <b>DAX queries</b> against the dataset</li>
  <li>Only the filtered rows selected in the report are extracted</li>
  <li>The flow then uses <b>Microsoft Graph APIs</b> to create and update Excel files automatically</li>
</ul>

<h3>💡 Pro Points</h3>
<ul>
  <li>Used <b>Microsoft Graph API</b> instead of traditional connectors — 
      allows <b>faster data writes</b> and supports patching up to <b>10,000 rows per call</b></li>
  <li>Built dynamic <b>DAX queries</b> that adjust automatically to report filters, 
      ensuring only relevant data is exported</li>
  <li>Separated outputs into <b>Summary vs Details</b> sheets for clarity in Excel</li>
  <li>Flow is modular: handles <b>local vs digital vendor categories</b> with reusable logic blocks</li>
  <li>Improved performance with <b>parallel branches</b> inside the flow for large datasets</li>
</ul>

<h3>🚀 Benefits</h3>
<ul>
  <li>No more manual exports — data is refreshed and accurate</li>
  <li>Finance and reporting teams get clean, filtered spreadsheets instantly</li>
  <li>Saves hours of repetitive work every month</li>
  <li>Keeps a consistent format for analysis and sharing</li>
</ul>

<h3>📷 Screenshots</h3>

***

<p align="center">
<img width="577" height="325" alt="Screenshot 2025-09-25 190811" src="https://github.com/user-attachments/assets/18619c7b-aae3-4126-84d3-2ed2a408aec0" />
</p>


***



<p align="center">

<img width="730" height="1140" alt="Screenshot 2025-09-23 184450" src="https://github.com/user-attachments/assets/bc318a3a-57e9-4080-b8a3-a29ac273b9dc" />
<img width="673" height="1144" alt="Screenshot 2025-09-23 184506" src="https://github.com/user-attachments/assets/b311f030-8c98-4623-b6fe-a8ee083d81b6" />
<img width="691" height="1045" alt="Screenshot 2025-09-23 184519" src="https://github.com/user-attachments/assets/b588cfe3-decb-48b6-9f88-86cd717bff8b" />
<img width="449" height="1220" alt="Screenshot 2025-09-23 184609" src="https://github.com/user-attachments/assets/c55038bb-6b87-4a92-ab9b-ca9d164b8934" />
<img width="452" height="1213" alt="Screenshot 2025-09-23 184620" src="https://github.com/user-attachments/assets/09634d8c-7191-431d-9e34-15346bbcb1fe" />

</p>

***

<p align="center">
<img width="957" height="582" alt="Screenshot 2025-09-23 184918" src="https://github.com/user-attachments/assets/19cb0443-435c-4135-b4fc-5d0b5e153a0f" />
<img width="1808" height="1118" alt="Screenshot 2025-09-23 184936" src="https://github.com/user-attachments/assets/8696b71c-76c2-4f2b-a799-d6d5e580b727" />

</p>

***

<h3>✅ Why It Matters</h3>
<p>
This automation cut down hours of manual exporting and copy-pasting. 
It gave Orion a reliable way to extract live Power BI data into Excel 
for finance, auditing, and client reporting — all with a single click.
</p>
