# Research: sources/linux/drivers/gpu/drm/xe/xe_mmio.h

## Purpose
`xe_mmio.h` is the public register-access interface for Xe MMIO regions. It declares probe, initialization, read/write, wait, verification, range, and SR-IOV VF-view helpers.

## Important APIs/Data Structures
The key inline is `xe_mmio_adjusted_addr()`, which adds `adj_offset` when a register address is below `adj_limit`. The header exposes byte, word, dword, and two-dword 64-bit reads; dword writes; RMW; write-and-verify; range checks; and masked wait functions.

## Control Flow
Callers initialize `struct xe_mmio` with `xe_mmio_init()` or probe helpers, then pass `struct xe_reg` values to read/write operations. Wait helpers use the same register access path as normal reads. Optional VF-view initialization clones a base MMIO region and offsets it for a particular VF.

## Dependencies
The header includes `xe_mmio_types.h` and forward-declares `xe_device` and `xe_reg`. It is consumed broadly by hardware programming code that already owns forcewake/runtime PM policy.

## Integration Points
MMIO consumers such as OA, MOCS, NVM, GT setup, and SR-IOV use this header. Register range validation tables in OA and other subsystems use `xe_mmio_in_range()`.

## Risks
The helper layer does not itself enforce forcewake, runtime PM, or register-specific side-effect rules. Callers must ensure the device is accessible, the register is legal for their context, and adjusted addresses match the intended MMIO view.

## Test/Build Signals
Compile coverage needs both `CONFIG_PCI_IOV` and normal builds. Runtime validation comes from tracepoints and warning paths in `xe_mmio.c`.
