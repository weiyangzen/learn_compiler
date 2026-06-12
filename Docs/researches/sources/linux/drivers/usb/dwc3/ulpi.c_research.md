# Research: sources/linux/drivers/usb/dwc3/ulpi.c

## Purpose
This file implements the DWC3 ULPI PHY bus interface. It registers ULPI read/write operations backed by DWC3 `GUSB2PHYACC` register transactions and applies a small PHY-specific configuration detection hook for known Microchip PHYs.

## Important APIs/Data Structures
- `dwc3_ulpi_init()` registers a ULPI interface and stores it in `dwc->ulpi`.
- `dwc3_ulpi_exit()` unregisters the interface.
- `dwc3_ulpi_read()` and `dwc3_ulpi_write()` implement `struct ulpi_ops`.
- `dwc3_ulpi_busyloop()` waits for the DWC3 PHY access DONE bit with timing based on ULPI's 60 MHz clock and optional extended/read cycles.
- `DWC3_ULPI_ADDR()` encodes normal and extended ULPI register addresses.

## Control Flow
ULPI init calls `ulpi_register_interface()` with DWC3 read/write callbacks, then probes the detected ULPI ID. Reads and writes program `GUSB2PHYACC` with `NEWREGREQ`, address, and optional write/data bits, then wait for `DONE`. If USB2 PHY suspend is active, the busy loop sleeps briefly before polling.

## Dependencies
The file depends on Linux ULPI core APIs, ULPI register definitions, delay helpers, DWC3 core register definitions, and `io.h` register accessors.

## Integration Points
- Used by DWC3 core when a ULPI USB2 PHY is present.
- Exposes a standard ULPI bus interface to PHY drivers while hiding DWC3's register transaction details.
- Sets `dwc->enable_usb2_transceiver_delay` for Microchip USB3340 based on vendor/product ID.

## Risks
- Busy-loop timing is hardware-sensitive; too-short waits can cause false timeouts, while long waits affect probe latency.
- Access while PHY suspend is active requires the explicit delay path; missing that can produce failed register transactions.
- Extended address encoding must match ULPI/DWC3 semantics or vendor-specific registers are inaccessible.

## Test/Build Signals
- Build requires ULPI core headers and DWC3 core definitions.
- Runtime signals include successful `ulpi_register_interface()`, readable ULPI vendor/product IDs, no `-ETIMEDOUT` from PHY accesses, and correct USB2 PHY behavior on boards using ULPI.
