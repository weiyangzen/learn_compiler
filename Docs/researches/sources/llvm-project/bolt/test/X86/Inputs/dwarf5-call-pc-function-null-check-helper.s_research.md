# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-call-pc-function-null-check-helper.s

## Purpose
This DWARF5 helper fixture models an optimized `helper(int, int)` function and includes `DW_AT_call_all_calls`. It is aimed at BOLT code paths that inspect call-related DWARF attributes and must tolerate functions without call-site PC entries.

## Important APIs/Data Structures
The executable symbol is `_Z6helperii`. The debug structures include a DWARF5 compile unit, a subprogram DIE with `DW_AT_call_all_calls`, two formal parameter DIEs for `z_` and `d_`, a base `int` type, `.debug_str_offsets`, `.debug_addr`, `.debug_str`, and `.debug_line`. Low-PC attributes are address-indexed through `.Laddr_table_base0`.

## Control Flow
The function body computes `z_ + d_` with `leal (%rdi,%rsi), %eax` and returns. It has no calls despite the subprogram-level call-all-calls marker, which is the point of the null-check scenario. Parameter locations are simple register expressions for `%edi` and `%esi`.

## Dependencies
The file depends on DWARF5 indexed string/address support, the call-related attribute `DW_AT_call_all_calls`, x86-64 register numbering in DWARF expressions, and optimized code generation with no frame. It also depends on `.debug_line` and CFI-free leaf-function assembly being accepted.

## Integration Points
BOLT consumers that build or rewrite call-site information must handle this input without assuming that `DW_AT_call_all_calls` implies non-null call-site DIEs or call PCs. It integrates with function relocation, formal-parameter location preservation, and DWARF5 call-attribute parsing.

## Risks
The key risk is a null dereference or invalid access in code that searches for call-site PCs under a subprogram marked with `DW_AT_call_all_calls`. Another risk is treating the leaf function as lacking debug coverage because it has no frame setup. Address-index relocation remains necessary even for this tiny function.

## Test/Build Signals
Expected signals are successful assembly and dwarfdump output showing `_Z6helperii`, two parameters, and `DW_AT_call_all_calls` with no actual call instructions. A BOLT regression should complete without crashing and preserve the helper's indexed low PC and parameter locations.
