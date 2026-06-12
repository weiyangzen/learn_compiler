# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-dualcu-loclist-helper.s

## Purpose
This helper fixture is the optimized/location-list variant of the dual-CU split-DWARF test. It defines `z`, `d`, and `_Z6helperii`, with a DWO location list for a parameter that changes representation during the function.

## Important APIs/data structures
The executable symbols are `_Z6helperii`, `z`, and `d`. The skeleton CU identifies `helper.dwo` with DWO ID `-5732284259998169791`. `.debug_loc.dwo` entry `.Ldebug_loc0` tracks `z_` from `%rdi` to a `DW_OP_GNU_entry_value` expression. `.debug_addr` contains `z`, `d`, `.Lfunc_begin0`, and `.Ltmp1`.

## Control flow
The optimized `helper` updates `z` and `d` using registers and RIP-relative memory accesses, multiplies the resulting values, and returns without a frame. `.Ltmp1` splits the parameter location after the first update, matching the entry-value expression in the DWO location list.

## Dependencies
This file depends on split-DWARF v4 address-index support and location-list support in `.debug_loc.dwo`. It is paired with the optimized dual-CU main fixture, so link-time symbol resolution for `_Z6helperii`, `z`, and `d` must remain conventional.

## Integration points
BOLT integration focuses on rewriting optimized function addresses and DWO location-list range endpoints while preserving the separate helper DWO unit. This file also supplies the callee for the main fixture's tail-call and declaration DIE.

## Risks
The key risk is stale location-list address-index/range data after BOLT moves `.Ltmp1` or the function body. Because the function has no frame, debugger recovery depends on register and entry-value expressions being preserved exactly.

## Test/build signals
Useful validation is clean assembly plus dwarfdump output showing one helper skeleton CU, a matching DWO CU, a valid `.debug_loc.dwo` list for `z_`, and `.debug_addr` entries resolving to the two globals, function start, and `.Ltmp1`.
