# Receipt printer
A simple api to connect a receipt printer to the web.

![Demonstration of using the API to print a short message](https://user-images.githubusercontent.com/18134219/166328383-10b13115-b04a-4ca1-ba1f-1b6fb0c0d7cc.gif)


Works on my Mac with [this USB POS Printer with 58mm Thermal Paper Rolls](https://www.amazon.com/Printer-58mm-Thermal-Paper-Rolls/dp/B005IKHL4U).

## Setting up
1. Set up a USB thermal printer in macOS Printers & Scanners or in CUPS on Linux. The app runs `lpr -l`, so it sends raw text to the default printer unless `LPDEST` selects a queue. Check available queues with `lpstat -p -d`.

   On TOM, the [`thermal` queue is declared in `.DOTFILES`](https://github.com/zimeg/.DOTFILES/pull/133). Once that configuration is applied, use `LPDEST=thermal yarn dev` to select it without changing the default printer.

2. Clone the repo, install dependencies, and create the directory where the app writes receipt files:

   ```sh
   git clone https://github.com/zimeg/receipt-printer.git
   cd receipt-printer
   yarn install
   mkdir -p prints
   ```

3. Start the app with `yarn dev` (or the `LPDEST` command above). From another terminal, send a JSON request:

   ```sh
   curl http://localhost:3000/ \
     -H 'Content-Type: application/json' \
     --data '{"msg":"hello from TOM"}'
   ```

The API listens on port 3000 on all interfaces and has no authentication. Restrict access to that port, and don't start the optional ngrok tunnel without access controls. A successful HTTP response does not confirm that the receipt printed.
