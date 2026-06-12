# Research: sources/linux/drivers/usb/host/isp116x.h

## Purpose
`isp116x.h` is the private hardware and state header for the ISP116x HCD. It defines chip register addresses and bitfields, transfer descriptor layout/accessors, completion-code translation, scheduling constants, private controller/endpoint structures, register access routines, debug helpers, and optional trace utilities.

## Important APIs/Data Structures
- Scheduling and transfer constants include `MAX_LOAD_LIMIT`, full-/low-speed transfer chunk limits, byte-time estimates, FIFO sizes, and `PERIODIC_SIZE`.
- Register definitions cover OHCI-like host registers, root-hub registers, hardware/DMA/microprocessor interrupt registers, FIFO ports, chip ID, scratch, reset, and buffer status.
- `struct ptd` is the packed Philips transfer descriptor with count, max-packet/endpoint, length/direction, and function-address fields.
- PTD accessor macros (`PTD_GET_*`, `PTD_*`) encode/decode bitfields.
- `cc_to_error[16]` maps PTD completion codes to Linux errno values.
- `struct isp116x` holds locks, register mappings, platform data, interrupt masks, root-hub shadow registers, async and periodic schedules, frame index, current ATL active list, FIFO lengths, and an atomic finishing flag.
- `struct isp116x_ep` holds endpoint-specific PTD state, PID, error count, data pointer, periodic placement, and async schedule node.
- Inline register helpers implement 16-/32-bit address/data register access with platform delay hooks.

## Control Flow
The header supplies the primitives used by `isp116x-hcd.c`. Register access writes an 8-bit register address to the address window, waits, then reads or writes 16-bit/32-bit data through the data window with required delays. PTD macros let the HCD build descriptors before FIFO writes and decode descriptors after FIFO reads. Schedule structures support one async list for control/bulk endpoints and a periodic tree for interrupt endpoints.

## Dependencies
The header assumes Linux USB, errno, seq_file, and architecture I/O types are available from the including C file. It depends on `struct isp116x_platform_data` from `<linux/usb/isp116x.h>` for board configuration and delay callbacks. Debug and trace helpers depend on `printk`, `seq_printf`, USB pipe helpers, and optional compile-time flags such as `VERBOSE`, `URB_TRACE`, and `PTD_TRACE`.

## Integration Points
- Included directly by `isp116x-hcd.c`.
- The register helper functions are intentionally kept out of line as static functions in this header so every access can include the chip-specific delay behavior.
- Debugfs output in `isp116x-hcd.c` uses `isp116x_show_regs_seq()`, while log diagnostics can use `isp116x_show_regs_log()`.
- The private structures are the HCD `hcd_priv` storage and endpoint `hep->hcpriv` storage used by USB core callbacks.

## Risks
- Register constants and bit masks must match the ISP116x hardware manual; mistakes affect all hardware communication.
- Delay behavior is compile-time selected with `USE_PLATFORM_DELAY` or `USE_NDELAY`; incompatible configuration is guarded, but inadequate delays remain a board-level risk.
- `struct ptd` packing/alignment is hardware-visible and must not change.
- PTD status code mapping is shared by completion logic, so changes can alter USB-core-visible errors.

## Test/Build Signals
The header is compiled as part of `isp116x-hcd.o` under `CONFIG_USB_ISP116X_HCD`. Build variants with debug/trace macros can catch format or helper drift. Runtime signals include correct chip ID reads, stable register dumps, valid FIFO PTD encoding/decoding, correct error propagation, and successful scheduling of async and interrupt endpoints.
