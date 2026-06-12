# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/inline-function-address.ll

## Purpose
This LLVM IR test ensures LLDB reports one logical function for a COMDAT/inlined-function-address scenario even when the same object is linked twice.

## Important APIs/data structures
The IR defines `@foo()` in a COMDAT with debug metadata for a `DISubprogram`. The query is `lldb-test symbols --find=function --name=foo --function-flags=full`.

## Control flow
`llc` lowers the IR to an object, `ld.lld` links the same object twice, and `lldb-test` searches for `foo`.

## Dependencies
It requires `lld`, `llc`, `ld.lld`, `lldb-test`, and `FileCheck`.

## Integration points
It tests LLDB symbol/function uniquing across linked duplicate COMDAT contributions and the mapping from LLVM debug metadata to function entries.

## Risks
LLDB could report duplicate `foo` functions, choose an address without a valid code contribution, or drop the function due to COMDAT folding.

## Test/build signals
The check expects one `Function` line for `"foo"` and explicitly checks that a second `Function` line for `"foo"` does not appear.
