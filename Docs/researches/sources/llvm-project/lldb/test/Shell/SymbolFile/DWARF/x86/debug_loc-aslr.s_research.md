# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_loc-aslr.s

## Purpose
This test checks legacy `.debug_loc` location-list interpretation when a module is loaded at a slide different from its link address, as with ASLR. It verifies both implicit compile-unit bases and explicit base-address selection entries.

## Important APIs/Data Structures
The file defines `_start`, `.debug_loc` lists for variables `x` and `y`, and `.debug_info` DIEs for a compile unit, subprogram, variables, and `int`. The location expressions use `DW_OP_const1u` and `DW_OP_stack_value`.

## Control Flow
`yaml2obj` creates a core dump, `llvm-mc` creates the object, and LLDB loads the object into the core with `image load --slide 0x470000`. `thread info` confirms the slid PC, and `frame variable` must evaluate `x = 47` and `y = 74`.

## Dependencies
Depends on the adjacent input YAML named by the test, `yaml2obj`, `llvm-mc`, LLDB core loading, and FileCheck.

## Integration Points
This integrates module load slides, frame variable evaluation, legacy location lists, and DWARF expression evaluation.

## Risks
Risks include applying the slide twice, failing to apply it to location-list address ranges, or mishandling explicit base-address entries.

## Test and Build Signals
Passing signals are a thread at `0x470001` in `_start`, `(int) x = 47`, and `(int) y = 74`.
