# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-return-pc-helper.s

## Purpose
This helper defines the callee used by the DWARF v5 return-PC main inputs. It represents `int foo0(int argc) { return argc; }` compiled with debug information.

## Important APIs/Data Structures
The runtime symbol is `_Z4foo0i`. The DWARF tree has one compile unit, a subprogram DIE with `DW_AT_call_all_calls`, a formal parameter `argc` with an expression location in `%rdi`, and an `int` base type. `.debug_addr` contains the function start for addrx low-PC references.

## Control Flow
The function copies `%edi` to `%eax` and returns. Debug labels mark the argument location and return line.

## Dependencies
The file depends on x86-64 calling conventions, DWARF v5 `.debug_addr`, string-offset tables, and CFI metadata. It has no call-site DIE of its own; it is consumed as a callee declaration/definition by the main return-PC tests.

## Integration Points
It links with `dwarf5-return-pc-main.s` and `dwarf5-return-pc-form-addr-main.s`. Those files call `_Z4foo0i` and include call-site metadata that should resolve to this helper's function.

## Risks
Because the code is trivial, most regressions will appear only in debug metadata. The formal parameter location and address-indexed low PC must remain valid after linking and BOLT rewriting.

## Test/Build Signals
The file should assemble with `_Z4foo0i`, a `.debug_addr` contribution, and a DWARF v5 subprogram DIE for `foo0`. In linked tests, symbol resolution for `_Z4foo0i` and call-origin metadata should remain coherent.
