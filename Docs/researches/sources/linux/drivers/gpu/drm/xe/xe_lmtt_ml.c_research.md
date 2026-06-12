# Research: sources/linux/drivers/gpu/drm/xe/xe_lmtt_ml.c

## Purpose
`xe_lmtt_ml.c` defines the multi-level LMTT format operations for platforms with 48-bit local memory host/guest address width.

## Important APIs/Data Structures
The file exports `const struct xe_lmtt_ops lmtt_ml_ops`. It uses 64-bit PDEs for directory levels and 32-bit PTEs for 2 MiB leaf mappings. Constants describe a level-2 root with one entry per VF, level-1 32 GiB chunks, level-0 2 MiB pages, and valid/address field encodings.

## Control Flow
`xe_lmtt.c` selects this ops table for graphics version 12.60 and newer. Allocation walks from root level 2 to level 1 to leaf level 0 using the ops table. Population encodes PF LMEM page offsets at level 0 and page-table BO addresses at levels 1 and 2.

## Dependencies
The file depends on Linux align, bitfield, log2, sizes helpers, `xe_lmtt_types.h`, and `xe_macros.h`.

## Integration Points
The ops table is consumed by the generic LMTT manager. Hardware programming in `xe_lmtt.c` only needs the root directory pointer; the table shape and PTE encoding come from this file.

## Risks
The 48-bit field math is encoded in masks and shifts. If hardware address width or page-size assumptions change, `lmtt_ml_pte_num()`, `lmtt_ml_pte_shift()`, and `lmtt_ml_pte_encode()` must change together. Misaligned offsets are warned but not converted into hard errors here.

## Test/Build Signals
Build-time checks ensure the 48-bit layout yields 8K L2 entries and 16K leaf entries. Runtime signals are successful large LMEM SR-IOV mappings and absence of MERT or LMTT faults.
