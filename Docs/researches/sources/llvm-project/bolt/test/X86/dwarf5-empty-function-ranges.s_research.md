# Research: sources/llvm-project/bolt/test/X86/dwarf5-empty-function-ranges.s

## Purpose

This test verifies BOLT's handling of a `DW_AT_ranges` function DIE whose original ranges do not map to any output function ranges after linking and rewriting. The source model uses basic-block sections and linker garbage collection so the helper function's range list becomes empty in the executable context BOLT sees.

## Important APIs and Data Structures

- The lit pipeline assembles, links with `-Wl,-gc-sections -fuse-ld=lld -Wl,--entry=main`, runs `llvm-bolt --update-debug-sections`, and compares pre- and post-BOLT debug-info dumps.
- The important DIE is a `DW_TAG_subprogram` for `helper` with `DW_AT_ranges`, `DW_AT_frame_base`, `DW_AT_linkage_name ("_Z6helperi")`, `DW_AT_name ("helper")`, type/external metadata, and child parameter/local DIEs.
- The assembly uses `.text._Z6helperi` and unique basic-block section fragments, plus analogous `main` fragments.
- DWARF v5 range lists are represented with `DW_FORM_rnglistx` and `.debug_rnglists`.

## Control Flow

Before BOLT, the `PRECHECK` expects the helper subprogram to show multiple zero-looking ranges. After BOLT rewrites debug sections, `POSTCHECK` expects the helper DIE to be normalized: the range attribute is gone from the checked sequence, ordinary descriptive attributes remain, and BOLT emits `DW_AT_low_pc (0x0)` plus `DW_AT_high_pc (0x1)` for an empty placeholder range.

## Dependencies

- Requires Linux, x86_64 ELF, LLD, linker garbage collection, and basic-block-section input layout.
- Depends on BOLT's range-list rewriting logic for functions whose output ranges disappear.
- Uses DWARF v5 range-list tables and address-base metadata.

## Integration Points

This file connects compiler-generated basic-block sections, linker section garbage collection, and BOLT debug rewriting. It tests that BOLT produces debugger-tolerable function DIE address attributes when it cannot preserve a meaningful range list.

## Risks

- Empty range lists can produce invalid or misleading function DIEs if BOLT leaves them unchanged.
- Replacing ranges with a synthetic low/high PC must not drop the function's identity metadata.
- The test depends on LLD section-GC behavior, so toolchain behavior changes can affect the precondition.

## Test and Build Signals

The pass signal is the pair of FileCheck prefixes. `PRECHECK` confirms the input helper DIE has `DW_AT_ranges`; `POSTCHECK` confirms the post-BOLT helper DIE keeps `frame_base`, linkage/name, declaration/type/external attributes and gains `DW_AT_low_pc 0x0` with `DW_AT_high_pc 0x1`.
