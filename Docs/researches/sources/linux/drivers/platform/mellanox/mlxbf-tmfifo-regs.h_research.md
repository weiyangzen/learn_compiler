# Research: sources/linux/drivers/platform/mellanox/mlxbf-tmfifo-regs.h

## Purpose
`mlxbf-tmfifo-regs.h` defines register offsets and bitfields for the BlueField TmFifo hardware used by the TMFIFO virtio transport driver. It covers the original split RX/TX resource layout and the BlueField-3 resource layout.

## Important APIs and Data Structures
- TX and RX register offsets include data, status, and control registers.
- Status bitfields define FIFO word count masks.
- Control bitfields define low watermark, high watermark, and maximum-entry fields for both TX and RX FIFOs.
- BlueField-3-specific macros provide offsets for RX/TX data in resource 0 and RX/TX status/control in resource 1.
- The file includes `<linux/types.h>` and `<linux/bits.h>` for fixed-width types and `GENMASK_ULL()`.

## Control Flow
- This header has no executable flow.
- `mlxbf-tmfifo.c` uses the macros during probe to assign `fifo->rx` and `fifo->tx` register pointers, then uses the bitfield masks while reading FIFO occupancy and programming watermarks.

## Dependencies
- Depends on Linux bit helpers.
- The numeric offsets and masks must match BlueField TMFIFO hardware register definitions.

## Integration Points
- Included directly by `mlxbf-tmfifo.c`.
- The BF3 macros integrate ACPI UID-based hardware generation detection with the driver’s register pointer setup.
- Watermark and occupancy masks are used by interrupt and worker scheduling logic in the TMFIFO virtio transport.

## Risks
- Incorrect masks or shifts would corrupt FIFO occupancy calculations or threshold programming, causing stuck RX/TX or interrupt storms.
- The same offset names are reused for RX and TX original layouts, but they are applied to different mapped resources; callers must choose the correct base.
- BF3 uses a different split of data and status/control resources, so extending hardware support requires explicit layout handling.

## Test and Build Signals
- Compile validation comes from building `mlxbf-tmfifo.c`.
- Runtime signals include successful FIFO size discovery from the control registers and functional virtio console/network traffic.
- Hardware-generation tests should cover both non-BF3 and BF3 ACPI UID layouts.
