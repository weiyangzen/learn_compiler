# Research: sources/linux/drivers/usb/cdns3/cdns3-gadget.h

## Purpose
This header defines the Cadence USBSS device-controller register interface, bit fields, TRB format, endpoint/request/device state structures, constants, and cross-file gadget APIs.

## Important APIs and Data Structures
`struct cdns3_usb_regs` maps device-controller registers including global USB config/status/command, endpoint selection/config/command/status, interrupt registers, on-chip buffer access, DMA transfer controls, TDL controls, and AXI controls. `struct cdns3_trb` is the DMA transfer-ring descriptor. `struct cdns3_endpoint` wraps `usb_ep` with request lists, TRB ring state, endpoint flags, stream state, and controller workaround metadata. `struct cdns3_request` wraps `usb_request` with TRB indexes and alignment state. `struct cdns3_device` wraps `usb_gadget`, gadget driver, registers, DMA pools, EP0 state, endpoint array, workqueues, selected endpoint cache, and on-chip memory accounting.

## Control Flow
The header itself does not run logic, but its macros encode how `cdns3-gadget.c` and `cdns3-ep0.c` program the controller: select endpoints, configure max packet and buffering, ring DRDY/ERDY, interpret endpoint status interrupts, set USB address and power states, build TRB control/length fields, and track setup/data/status stages.

## Dependencies
It depends on Linux USB gadget types, DMA direction definitions, bitfield helpers, endian types, lists, workqueues, spinlocks, DMA pools, and device I/O memory access conventions supplied by the including C files.

## Integration Points
This is the shared contract between EP0 handling, non-control gadget handling, debug/trace formatting, and role initialization. It also exposes helper prototypes needed across the CDNS3 gadget compilation units, including endpoint configuration, request allocation/free, halt/wedge, giveback, rearming, wakeup, and speed detection.

## Risks
Register field definitions must match the Cadence IP revision in use. Structure fields are tightly coupled to interrupt and DMA-ring algorithms, so flag or index misuse can corrupt transfer state. `CDNS3_ENDPOINTS_MAX_COUNT` maps endpoint number and direction into one array, with EP0 IN and OUT sharing state; callers must use `cdns3_ep_addr_to_index()` consistently. Version-specific fields such as TDL-from-TRB and stream behavior need matching runtime checks.

## Test and Build Signals
Build signals include successful compilation of `cdns3-gadget.o`, `cdns3-ep0.o`, `cdns3-debug.h` users, and tracepoint users. Runtime signals include correct register programming during EP0 and non-control endpoint setup, reliable TRB ownership transitions, accurate endpoint array indexing, and stable behavior across controller versions V1, V2, V3, and TI-specific revisions.
