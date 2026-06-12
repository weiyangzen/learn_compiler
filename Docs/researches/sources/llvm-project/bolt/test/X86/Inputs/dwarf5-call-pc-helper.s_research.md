# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-call-pc-helper.s

## Purpose
This file defines the simple helper function used by DWARF v5 call-PC tests. It represents `int helper(int z_, int d_) { return z_ + d_; }` and provides a concrete callee for `main` fixtures that encode `DW_TAG_call_site` metadata.

## Important APIs/data structures
The exported API is `_Z6helperii`, the Itanium C++ ABI name for `helper(int, int)`. Its DWARF data includes one compile unit, one `DW_TAG_subprogram`, two `DW_TAG_formal_parameter` DIEs for `z_` and `d_`, an `int` base type, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_line`. The address table has a single base entry for `.Lfunc_begin0`.

## Control flow
The function accepts arguments in `%edi` and `%esi`, computes the sum with `leal (%rdi,%rsi), %eax`, and returns. There are no branches and no call sites in this file.

## Dependencies
The file depends only on the x86-64 calling convention and DWARF v5 assembler directives. It is normally linked with one of the `dwarf5-call-pc-*main.s` files so the declaration DIE in the main unit can resolve to an actual function symbol.

## Integration points
For BOLT, this object supplies a real function body and address range for `_Z6helperii`. It lets call-site tests distinguish a valid call origin/callee from malformed call-PC metadata in the caller.

## Risks
Because the code is intentionally trivial, small compiler-output changes can alter DIE offsets, string indexes, or address-table indexes that caller fixtures may implicitly rely on. Recompiling with a different compiler version without updating checks may make debug dumps differ.

## Test/build signals
Expected signals are clean assembly, link success with call-PC main fixtures, a callable `_Z6helperii` symbol, and DWARF dumps showing a valid `DW_TAG_subprogram` with two register-backed parameters.
