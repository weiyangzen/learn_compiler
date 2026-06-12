# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-subprogram-multiple-ranges-main.s

## Purpose
This fixture represents `main.cpp` built with `-fbasic-block-sections=all`, `-ffunction-sections`, and DWARF v4. It tests subprogram DIEs whose address coverage is expressed with `.debug_ranges` because function code is split across multiple text sections.

## Important APIs/Data Structures
The executable symbols are `_Z7doStuffi` and `main`. `_Z7doStuffi` is split into the base section plus unique basic-block sections `_Z7doStuffi.__part.1` and `_Z7doStuffi.__part.2`. The debug data includes a CU with `DW_AT_ranges`, a `doStuff` subprogram DIE with its own `DW_AT_ranges`, a `main` subprogram DIE with low/high PC, formal parameter DIEs, base and pointer types, and `.debug_ranges` entries `.Ldebug_ranges0` and `.Ldebug_ranges1`.

## Control Flow
`doStuff(int)` stores the argument, tests it, branches to an increment block when nonzero, then flows to a return block. Because the blocks live in different sections, the function address range is non-contiguous. `main` stores its arguments and calls `_Z7doStuffi`. The CU-level range list covers both functions, while the subprogram range list isolates the split `doStuff` pieces.

## Dependencies
The file depends on assembler support for ELF unique sections and `.cfi_*` directives across split basic-block sections. The DWARF relies on v4 `.debug_ranges` offset references through `DW_FORM_sec_offset`, string references in `.debug_str`, and a normal `.debug_line` table.

## Integration Points
BOLT must map range-list entries for functions whose basic blocks may move independently. This input integrates with range rewriting, function discovery from fragmented sections, line-table preservation, and CFI handling for basic-block-section binaries.

## Risks
The main risk is dropping one of the unique-section ranges or merging ranges incorrectly after layout changes. Another risk is mismatching CU-level and subprogram-level range lists: the CU list must cover all contributed code, while the `doStuff` list must not accidentally absorb `main`. CFI state also crosses artificial function parts and must remain consistent.

## Test/Build Signals
Useful signals are successful assembly, `llvm-dwarfdump --debug-ranges` showing multiple entries for `doStuff`, and BOLT output where `doStuff` and `main` remain discoverable with valid source lines. A regression should verify that no rewritten range points to zero or to an unrelated function section.
