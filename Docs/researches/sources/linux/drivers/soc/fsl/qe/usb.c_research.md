# Research: sources/linux/drivers/soc/fsl/qe/usb.c

## Purpose
This file provides a small exported helper to route a QUICC Engine clock source to the QE USB clock selector. It optionally programs BRG rates before selecting the source in CMXGCR.

## Important APIs and Data Structures
The only exported API is `qe_usb_clock_set(enum qe_clock clk, int rate)`. It maps selected `QE_CLK*` and `QE_BRG*` values to `QE_CMXGCR_USBCS_*` fields and writes the global QE mux register under `cmxgcr_lock`.

## Control Flow
The function translates the requested clock, rejects unknown values with `-EINVAL`, programs a BRG divisor via `qe_setbrg` when the source is a BRG, takes the global CMXGCR spinlock, updates the USB clock selection field, releases the lock, and returns success.

## Dependencies
It depends on QE global IMMR state, QE clock helpers, big-endian mux register helpers, and `cmxgcr_lock`.

## Integration Points
QE USB controller drivers can call this helper during clock setup. It shares the same CMXGCR register as other QE mux users, so lock coordination matters.

## Risks
Only a fixed set of clocks is supported. Passing an unsupported clock logs an error and fails. BRG rate programming happens before the mux lock and may affect other users of the same BRG if board configuration is wrong.

## Test and Build Signals
Build signals are exported symbol resolution for QE USB users. Runtime tests should cover every accepted clock, invalid clock rejection, and correct CMXGCR field changes under concurrent mux users.
