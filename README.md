# PrintATM — Self-Service Printing Kiosk

PrintATM is a self-service printing kiosk built for our college **Science Blast**. It removes the two biggest problems with campus printing: long queues at the print shop, and having to hand personal documents to a shopkeeper.

## How it works

1. **Scan the QR** shown on the kiosk screen with your phone.
2. **Upload your document** from your phone (PDF, Word, images and more).
3. **Choose print options** — number of pages, black & white or colour, copies, paper size.
4. **Pay online** by scanning the UPI QR code.
5. **Collect your print** — the machine prints instantly and shows progress on screen.

## Tech stack

- **Frontend:** React + TypeScript + Vite + Tailwind CSS (kiosk display + mobile upload pages)
- **Backend:** Node.js + Express + TypeScript
- **Database:** Prisma ORM (SQLite locally, PostgreSQL-ready for cloud)
- **Payments:** UPI QR payments, Razorpay integration
- **Printing:** Real printer driver with a simulator mode for development, printer status monitoring
- **File handling:** Upload validation, document analysis and preview, Office-to-PDF conversion
- **Deployment:** Render / Netlify configuration included, Docker support

## Project structure

```
client/   React frontend — kiosk screen, mobile upload, payment, printing screens
server/   Express backend — sessions, uploads, payments, print jobs, printer services
netlify/  Serverless API function for cloud deployment
```

## Getting started

```bash
# Install everything (root, server, client)
npm run install:all

# Copy environment template and fill in your values
cp .env.example .env

# Run server + client together in development
npm run dev
```

The client runs on `http://localhost:5173` and the server on `http://localhost:3001` by default.

> **Note:** Payment and printer settings come from environment variables (see `.env.example`). Set `USE_PRINTER_SIMULATION=true` to try the full flow without a physical printer, and `DEMO_MODE=true` to simulate payment.

## Built by

**Tanvi Patel** — BSc AI, St. Xavier's College, Ahmedabad
Portfolio: [tanvi.creativeinfo.store](https://tanvi.creativeinfo.store)
