# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc.h

## Purpose
This header is the central hardware and software contract for the Broadcom BDC USB3.0 gadget controller driver. It defines register offsets, bit fields, command/status encodings, buffer descriptor formats, endpoint/controller state structures, inline MMIO helpers, and cross-file prototypes.

## Important APIs and Data Structures
Important hardware definitions include BDC register offsets such as `BDC_CMDSC`, `BDC_USPC`, `BDC_BDCSC`, endpoint status registers, SRR registers, command opcodes, port status bits, link speeds, BD flags, status report types, and transfer status codes. Transfer limits are encoded through `NUM_SR_ENTRIES`, `NUM_BDS_PER_TABLE`, `NUM_TABLES`, `NUM_TABLES_ISOCH`, `BD_MAX_BUFF_SIZE`, and `MAX_XFR_LEN`.

Primary structures are `struct bdc_bd`, `struct bdc_sr`, `struct bd_table`, `struct bd_list`, `struct bd_transfer`, `struct bdc_req`, `struct bdc_scratchpad`, `struct bdc_ep`, `struct bdc_cmd_params`, `struct srr`, and `struct bdc`. `struct bdc` holds the gadget, lock, PHYs, endpoint array, registers, scratchpad, status ring, EP0 requests/state, device status bits, DMA pool, callbacks, delayed function-wake work, and optional clock.

## Control Flow
This header does not execute control flow, but it shapes all BDC control paths. `bdc_core.c` uses controller lifecycle fields and register bits, `bdc_cmd.c` builds commands from opcode macros, `bdc_ep.c` manipulates BD lists and EP0 state, and `bdc_udc.c` dispatches status reports through the function-pointer arrays declared in `struct bdc`.

## Dependencies
It includes Linux kernel, USB, gadget, DMA, debugfs, spinlock, list, unaligned-access, and USB chapter 9 headers. Consumers depend on the shared conversion macros `to_bdc_ep`, `to_bdc_req`, and `gadget_to_bdc`, and on the inline `bdc_readl()`/`bdc_writel()` wrappers.

## Integration Points
The exported prototypes connect the BDC compilation units: controller operations, UDC registration, reinit, transfer notification, status report handlers, and EP0 XSF handlers. The structure layout is the ABI between command, endpoint, core, UDC, and debug code inside the driver.

## Risks
Many register and bitfield definitions directly encode hardware ABI; mistakes cause silent MMIO misprogramming. The file defines `BDC_PSP(p)` twice, which is harmless but signals duplication. Endpoint array indexing uses BDC hardware convention with index 1 for EP0 and paired OUT/IN endpoint numbering, so off-by-one errors are a persistent risk.

## Test and Build Signals
Compile success across all BDC objects validates that shared prototypes and structure fields match. Runtime validation appears through correct command completion, SRR dispatch, endpoint enumeration, remote wake behavior, and absence of invalid endpoint/status warnings.
