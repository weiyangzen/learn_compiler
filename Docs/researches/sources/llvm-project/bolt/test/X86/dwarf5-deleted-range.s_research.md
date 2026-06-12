# Research: sources/llvm-project/bolt/test/X86/dwarf5-deleted-range.s

## Purpose

This test verifies that BOLT correctly updates DWARF DIEs for code ranges that disappear during binary rewriting. The input program was modified from a conditional call to `foo()` so the branch jumps over the call block, leaving the block unreachable and eligible for deletion.

## Important APIs and Data Structures

- The lit pipeline uses `llvm-mc`, `%clang -no-pie`, `llvm-bolt --update-debug-sections`, and `llvm-dwarfdump --show-children --name=main --debug-info`.
- The important DWARF records are `DW_TAG_subprogram` for `main`, `DW_TAG_inlined_subroutine` for the inlined `foo`, and `DW_TAG_call_site` for the deleted call.
- The test also includes `.debug_loclists` for parameters, `.debug_abbrev`, `.debug_info`, `.debug_addr`, and related v5 sections.
- The expected post-BOLT representation uses zero low/return PCs for deleted-code DIEs.

## Control Flow

The assembly has a `jmp .LBB0_2` where the original conditional branch would have allowed a call to `puts`. BOLT processes the executable and removes or disregards the unreachable block when rewriting code. The debug-info dump for `main` is then checked to ensure the inlined-subroutine `DW_AT_low_pc` and call-site `DW_AT_call_return_pc` are updated to `0x0000000000000000`.

## Dependencies

- Requires Linux and non-PIE x86_64 linking to keep address expectations stable enough for the test.
- Depends on BOLT's ability to detect deleted code ranges and rewrite DWARF v5 address attributes.
- Uses `DW_FORM_addrx`, `DW_FORM_data4`, `DW_FORM_loclistx`, location lists, and call-site/debug-inline DIEs.

## Integration Points

This file targets the integration between BOLT's control-flow/code-layout transformations and DWARF range/address rewriting. It is not about `.debug_names`; it checks that debug DIEs still have safe, explicit address values when their original machine-code ranges no longer exist.

## Risks

- Leaving stale addresses for deleted blocks can make debuggers point into unrelated rewritten code.
- Dropping the DIEs entirely could lose useful inline/call-site provenance; this test expects preservation with zeroed addresses.
- Location-list and call-site updates must stay consistent with function-level range rewriting.

## Test and Build Signals

The pass signal is that `FileCheck` finds a `DW_TAG_inlined_subroutine` with `DW_AT_low_pc` equal to zero and a `DW_TAG_call_site` with `DW_AT_call_return_pc` equal to zero in the post-BOLT `main` debug-info dump.
