# Research: sources/llvm-project/lld/test/COFF/Inputs/alpha.ll

## Purpose
Provides a tiny LLVM IR DLL input defining `_DllMainCRTStartup` and a `dllexport` function `f`.

## Important APIs/Data Structures
Exports IR functions `_DllMainCRTStartup` and `f`; `f` carries the `dllexport` attribute and both functions return void.

## Control Flow
The test compiler lowers the two functions to COFF symbols; the linker then uses the CRT startup as an entry-like symbol and observes automatic export metadata for `f`.

## Dependencies
Depends on LLVM IR syntax and the COFF backend used by tests.

## Integration Points
Used as an input fixture for COFF export/import or DLL-linking tests that need a provider of `f`.

## Risks
Changing names or removing `dllexport` would break tests that depend on export-table contents. The file intentionally has no target triple, so tests may supply one externally.

## Test/Build Signals
Build signal is successful assembly/compilation with llvm-as/llc or clang in the lit pipeline; linker tests inspect produced exports.
