# Research: sources/linux/drivers/media/platform/xilinx/xilinx-vip.h

## Purpose
This header defines shared Xilinx Video IP register constants, common size limits, pad identifiers, format metadata, the base `xvip_device`, and helper prototypes/inlines used by Xilinx subdevice drivers.

## Important APIs/data structures
`struct xvip_device` wraps a V4L2 subdevice, device pointer, MMIO base, clock, and saved control register. `struct xvip_video_format` maps Xilinx video format properties to media bus codes and V4L2 fourccs. Inline helpers include `xvip_read`, `xvip_write`, `xvip_clr`, `xvip_set`, `xvip_reset`, `xvip_start`, `xvip_stop`, suspend/resume helpers, frame-size accessors, register-update helpers, and version logging. Exported helper prototypes include format lookup, OF format parsing, subdev enumeration, and resource init/cleanup.

## Control flow
The header itself has no standalone flow, but its inlines are used in probe, stream start/stop, format setup, and PM paths. Stream start sets software enable and register-update bits; stop clears software enable; suspend saves and clears enable; resume restores the saved control state with enable set.

## Dependencies
It depends on Linux bit operations, MMIO helpers, and V4L2 subdevice types. Consumers must provide a valid remapped register base and prepared clock through `xvip_init_resources()`.

## Integration points
TPG, VTC, DMA/VIPP, and CSI-related code use the shared size limits, pad IDs, register definitions, and format helpers. The register constants align Xilinx IP cores around common control, status, error, version, active-size, and encoding registers.

## Risks
The active-size masks in this header are 11-bit while VTC has its own 13-bit limits, so consumers must use the correct limits for their hardware block. Inline MMIO helpers assume valid `iomem`; calling them before resource init or after cleanup is unsafe.

## Test/build signals
Build signals include successful compilation of users of `xvip_*` helpers and no unresolved exports from `xilinx-vip.c`. Runtime signals include version logging, correct frame dimensions in hardware registers, and clean suspend/resume behavior.
