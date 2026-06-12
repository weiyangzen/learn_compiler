# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-call-site-change-low-pc-main.s

## Purpose
This main split-DWARF fixture pairs with the helper object to test BOLT rewriting of `DW_TAG_GNU_call_site` low-PC attributes. It defines `use`, `main`, globals `x` and `y`, and a declaration for external `helper`.

## Important APIs/data structures
Executable symbols include `_Z3usePiS_`, `main`, `x`, and `y`, with a tail call to `_Z6helperii@PLT`. The DWO debug tree has global variables, a concrete `use` subprogram, a concrete `main` subprogram, a declaration DIE for `helper`, pointer/base types, and a `DW_TAG_GNU_call_site` with `DW_AT_GNU_tail_call` and `DW_AT_low_pc` encoded as an address index. `.debug_loc.dwo` entry `.Ldebug_loc0` tracks `argv` across register and entry-value states.

## Control flow
`use` mutates two pointed-to integers and returns. `main` stores `argc` to `x`, computes and stores `argc + 3` to `y`, then tail-calls `helper(x, y)`. The call-site DIE corresponds to the tail-call label `.Ltmp3`, represented in `.debug_addr`.

## Dependencies
The file depends on the helper object providing `_Z6helperii` and on split-DWARF v4 GNU address-index semantics. It also depends on BOLT preserving tail-call metadata and updating low-PC indices when code layout changes.

## Integration points
The main integration point is the `DW_TAG_GNU_call_site` child of `main`, which references the helper declaration and has an address-index low PC. BOLT's debug-info rewriter must map the rewritten instruction address back through `.debug_addr` and keep the DWO DIE consistent with the skeleton CU.

## Risks
The address table contains multiple kinds of entries (`x`, `y`, function starts, tail-call site, and `.Ltmp1`), so inserting or reordering entries can corrupt unrelated variable and call-site attributes. The call-site low-PC is especially fragile because it points at a control-flow transfer rather than a function start.

## Test/build signals
A healthy build assembles and links with the helper fixture. Post-BOLT validation should show a `DW_TAG_GNU_call_site` under `main`, marked as a tail call, whose low-PC resolves to the rewritten tail-call location and whose abstract origin still points at the `helper` declaration.
