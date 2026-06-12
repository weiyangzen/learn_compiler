# Research: sources/linux/drivers/fpga/xilinx-core.h

## Purpose
This header defines the small contract between Xilinx slave-configuration transport drivers and the shared Xilinx FPGA manager core.

## Important APIs/Data Structures
`struct xilinx_fpga_core` exposes public fields `dev` and `write`. `dev` identifies the underlying transport device, and `write` streams raw configuration bytes. Private fields `prog_b`, `init_b`, and `done` are owned by `xilinx-core.c` after probe. `xilinx_core_probe()` registers the FPGA manager around a populated core object.

## Control Flow
Transport probes allocate or embed `struct xilinx_fpga_core`, assign `dev` and `write`, then call `xilinx_core_probe()`. After that, manager callbacks in `xilinx-core.c` use the private GPIO descriptors and call back into the transport write function for actual bitstream transfer and completion padding.

## Dependencies
The header includes `linux/device.h` and forward-uses GPIO descriptors through fields populated by the core implementation. It must stay consistent with `xilinx-core.c`.

## Integration Points
It is included by `xilinx-spi.c`, `xilinx-selectmap.c`, and the core implementation. It is the local ABI that lets new Xilinx transports reuse the same PROGRAM_B/INIT_B/DONE manager sequencing.

## Risks
Callers must not touch the private GPIO fields. `write` must be valid and must clock bytes exactly as the hardware transport requires; the core has no transport-specific validation.

## Test/Build Signals
Compile-time signals are successful inclusion by transport drivers and matching `xilinx_core_probe()` prototype. Runtime validation comes through transport driver probe and FPGA manager programming paths.
