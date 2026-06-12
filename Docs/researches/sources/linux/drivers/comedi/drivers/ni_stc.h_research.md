# Research: sources/linux/drivers/comedi/drivers/ni_stc.h

## Purpose

`ni_stc.h` is the hardware contract header for National Instruments DAQ-STC, related board-specific register layouts, and the shared NI driver private state. It defines register offsets, bitfield helpers, board metadata, and the core per-device structure used by the NI Comedi drivers.

## Important APIs/data structures

- Hundreds of `#define` values describe DAQ-STC register numbers and bit encodings, including AI/AO command, mode, status, interrupt, RTSI, clock, FIFO, and reset controls.
- The header also defines family- and board-specific registers for E-series, 611x, 6143, 67xx, and M-series hardware outside the base STC map.
- `enum ni_reg_type` classifies board register families such as `ni_reg_normal`, `ni_reg_611x`, `ni_reg_625x`, `ni_reg_628x`, and `ni_reg_6143`.
- `struct ni_board_struct` captures static board capabilities: channel counts, FIFO depths, range tables, register family, digital features, and calibration DACs.
- `struct ni_private` is the central runtime state block, holding soft copies of many hardware registers, DMA/MITE resources, cached EEPROM/calibration data, family flags, and `struct ni_route_tables routing_tables`.
- Constants like `MAX_N_AO_CHAN`, `NUM_GPCT`, and `NUM_RTSI_SHARED_MUXS` size important arrays in the runtime state.

## Control flow

The header itself is declarative, but it strongly shapes runtime control flow elsewhere. Driver code composes register writes using the macros here, dispatches family behavior based on `enum ni_reg_type`, allocates and fills `struct ni_private`, and uses its soft-copy fields to coordinate interrupt handling, routing setup, DMA ownership, and calibration flows. The long comments on RTSI shared-mux semantics document the intended resource-management model and explain why `rtsi_shared_mux_usage[]`, `rtsi_shared_mux_reg`, and `rgout0_usage` exist.

## Dependencies

- `ni_tio.h` for counter/timer integration.
- `ni_routes.h` for the routing-table type stored in `struct ni_private`.
- Linux kernel types and synchronization primitives pulled in transitively by users of this header.

## Integration points

- Shared by NI driver implementations such as `ni_pcimio` and the routing code.
- Route-value tables in `ni_routing` conceptually map onto many of the mux encodings documented here.
- The board and private structures bridge PCI attach logic, counter support, DMA setup, calibration, and routing resource management.

## Risks

- This header centralizes low-level hardware knowledge; incorrect bit definitions propagate widely and are difficult to diagnose.
- Several comments explicitly note documentation ambiguity, especially around RTSI direction semantics and some family-specific mux behavior.
- `struct ni_private` is large and stateful, so invariants around soft-copy registers and DMA pointers are maintained only by convention in consumers.

## Test/build signals

- Successful compilation across multiple NI driver translation units is the minimum signal because many build paths depend on these macros and structures.
- Family-specific register definitions for 611x, 6143, 67xx, and M-series provide obvious targets for board-specific regression tests.
- The detailed comments about ambiguous or inferred hardware behavior highlight high-value areas for hardware-backed validation rather than relying only on compile-time checks.
