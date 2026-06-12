# Research: sources/linux/drivers/gpu/drm/xe/xe_mmio_types.h

## Purpose
`xe_mmio_types.h` defines the shared MMIO data structures used by the Xe register access layer.

## Important APIs/Data Structures
`struct xe_mmio` stores the owning tile, IO memory pointer, optional SR-IOV VF GT backpointer, register-space size, and address adjustment limit/offset. `struct xe_mmio_range` stores inclusive start and end offsets for register validation tables.

## Control Flow
The file has no executable control flow. Runtime code fills `struct xe_mmio` during probe or view initialization, then read/write helpers consume it to adjust and access register addresses.

## Dependencies
It includes `<linux/types.h>` and forward-declares `xe_gt` and `xe_tile`. The type is shared by low-level probe, MMIO helpers, and many register programming modules.

## Integration Points
`xe_mmio` is embedded or referenced in device, tile, and GT structures. OA and other subsystems use `xe_mmio_range` arrays to validate user-provided register addresses.

## Risks
The address adjustment fields are powerful; if initialized incorrectly, all low-address register accesses can shift to unintended offsets. `regs_size` describes register range, not necessarily the full iomap size, so callers must not treat it as the full BAR length.

## Test/Build Signals
Build coverage is broad because this header is included by `xe_mmio.h`. Runtime correctness is indicated by successful tile probing and stable register access across single-tile, multi-tile, and SR-IOV configurations.
