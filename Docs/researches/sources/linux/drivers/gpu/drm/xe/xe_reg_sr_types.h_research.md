# Research: sources/linux/drivers/gpu/drm/xe/xe_reg_sr_types.h

## Purpose
Defines the register save/restore table entry and container types.

## Important APIs/Data Structures
- `struct xe_reg_sr_entry` stores the encoded register plus clear, set, and readback masks.
- `struct xe_reg_sr` stores an xarray of entries, a human-readable name, and optional KUnit error count.

## Control Flow
No functions are implemented; these structures are populated by RTP and direct save/restore helpers.

## Dependencies
Includes Linux types, xarray, and Xe register definition types.

## Integration Points
Shared by `xe_reg_sr.c`, `xe_reg_whitelist.c`, and RTP action processing.

## Risks
The xarray key is register address, so encoded register attributes such as MCR/masked must be compatible for entries sharing an address.

## Test/Build Signals
KUnit builds can observe `errors`; normal builds validate through compiler type checking and runtime register programming checks.
