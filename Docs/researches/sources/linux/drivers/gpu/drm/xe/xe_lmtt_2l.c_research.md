# Research: sources/linux/drivers/gpu/drm/xe/xe_lmtt_2l.c

## Purpose
`xe_lmtt_2l.c` defines the two-level LMTT format operations for platforms with 35-bit or optional 37-bit local memory host/guest address width.

## Important APIs/Data Structures
The file exports `const struct xe_lmtt_ops lmtt_2l_ops`. It defines `lmtt_2l_pde_t` and `lmtt_2l_pte_t` as 32-bit entries, constants for PDE/PTE valid bits and address fields, and helper functions for root level, entry counts, entry sizes, shifts, indexes, and encoding.

## Control Flow
`xe_lmtt.c` selects this ops table for devices that do not use multi-level LMTT. The manager calls these functions to size page-table BOs, compute indexes for VF offsets, and encode directory and leaf entries before writing them into VRAM-backed LMTT tables.

## Dependencies
The file depends on Linux align, bitfield, log2, and sizes helpers, plus `xe_lmtt_types.h` and `xe_macros.h`. `CONFIG_DRM_XE_LMTT_2L_128GB` selects 37-bit, 128 GiB mode; otherwise it uses 35-bit, 32 GiB mode.

## Integration Points
The ops table is referenced by `xe_lmtt.c` through `extern const struct xe_lmtt_ops lmtt_2l_ops`. Its encoding must match hardware's two-level LMTT directory and per-VF leaf table format.

## Risks
Field widths depend on `LMTT_2L_HAW`; incorrect Kconfig selection changes maximum addressability and table size. The root-level `lmtt_2l_pte_index()` returns zero because root indexing by VFID is handled by `xe_lmtt.c`, not by address. Encoding only warns on misalignment or field overflow, so callers must enforce valid ranges.

## Test/Build Signals
Build-time `BUILD_BUG_ON()` checks validate expected entry counts for 35-bit and 37-bit modes. Runtime validation comes indirectly through successful SR-IOV VF LMTT mapping and lack of LMTT faults.
