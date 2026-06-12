# Research: sources/llvm-project/bolt/test/X86/dwarf4-invalid-reference-die-offset-with-internal-dwarf-error-invalid-die.s

## Purpose

This lit test verifies that `llvm-bolt --update-debug-sections` does not assert when a DWARF4 DIE reference points at an invalid DIE offset. It expects BOLT to emit an internal DWARF warning while avoiding a broader "Referenced DIE offsets not in .debug_info" diagnostic.

## Important APIs/Data Structures

- `llvm-mc` assembles the hand-modified x86_64 input with DWARF4 sections.
- `%clang` links the object with `-dwarf-4` and `-Wl,-q`.
- `llvm-bolt --update-debug-sections -v 1` rewrites debug sections and exposes diagnostic behavior.
- `llvm-dwarfdump --show-form --verbose --debug-info` confirms the original variable has a `DW_AT_type [DW_FORM_ref4]` reference resolving to the invalid CU-relative offset.
- The relevant DWARF records are `DW_TAG_variable`, `DW_TAG_structure_type`, `DW_TAG_member`, `DW_TAG_base_type`, and subprogram DIEs for `load`, `store`, and `main`.

## Control Flow

The assembly builds simple code for `load`, `store`, and `main`, plus static storage for a split `pair` object. The `.debug_abbrev` and `.debug_info` content is manually shaped so a variable DIE's `DW_AT_type` uses `DW_FORM_ref4` to reference an invalid offset. The RUN pipeline assembles, links, runs BOLT while capturing stderr/stdout, and checks that BOLT reports the internal invalid referenced DIE warning instead of crashing or reporting the excluded message.

## Dependencies

The test depends on Linux, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, `FileCheck`, ELF x86_64 assembly, and DWARF4 forms. It also depends on linker behavior preserving enough relocation/debug information through `-Wl,-q` for BOLT to process the debug sections.

## Integration Points

This file integrates with BOLT's DWARF DIE reference validation and debug-info update path. It specifically covers error handling for malformed input in `.debug_info`, ensuring BOLT reports recoverable internal DWARF errors while still producing diagnostics usable by LLVM's test suite.

## Risks

The test is sensitive to the exact warning text and to how `llvm-dwarfdump` formats invalid `DW_FORM_ref4` references. If BOLT changes malformed-reference recovery or consolidates diagnostics, the FileCheck expectations may need adjustment. Because the assembly is manually modified, small offset changes can accidentally make the reference valid or invalid in a different way.

## Test/Build Signals

Passing signals are the `CHECKBOLT` warning for an invalid referenced DIE offset, absence of the excluded "Referenced DIE offsets not in .debug_info" line, and `llvm-dwarfdump` showing the variable's `DW_AT_type [DW_FORM_ref4]` reference to `cu + 0x008f`.
