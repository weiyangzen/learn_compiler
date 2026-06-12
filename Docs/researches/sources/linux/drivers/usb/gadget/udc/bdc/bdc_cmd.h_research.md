# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_cmd.h

## Purpose
This header declares the BDC command-operation API shared between command implementation and the rest of the BDC driver.

## Important APIs and Data Structures
It declares command helpers for addressing the device, configuring and deconfiguring endpoints, stopping endpoints, setting and clearing stalls, changing endpoint buffer-list address, and issuing two forms of function wake notification. All functions operate on `struct bdc`, `struct bdc_ep`, endpoint numbers, DMA addresses, or interface numbers.

## Control Flow
The header itself has no executable control flow. It establishes that callers in endpoint and UDC code can synchronously request hardware command processor operations implemented in `bdc_cmd.c`.

## Dependencies
It depends on prior visibility of `struct bdc`, `struct bdc_ep`, `dma_addr_t`, `u32`, and `u8`, normally provided through `bdc.h` and kernel headers in including C files.

## Integration Points
`bdc_ep.c` includes this header for endpoint configuration, stall, clear-stall, stop, BLA, and SET_ADDRESS handling. `bdc_udc.c` includes it for remote/function wake paths.

## Risks
The header does not include `bdc.h` itself, so include order matters. It also exposes synchronous operations that require callers to respect locking and hardware state.

## Test and Build Signals
Compile-time signals are unresolved prototype or type errors if command declarations drift from `bdc_cmd.c` definitions or caller expectations.
