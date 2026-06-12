# Research: sources/llvm-project/lld/test/COFF/Inputs/gamma.ll

## Purpose
Provides an IR module that defines `__imp_f` and `mainCRTStartup` while declaring `f`.

## Important APIs/Data Structures
Declares `void @f()`, defines `void @__imp_f()`, and defines `mainCRTStartup` that tail-calls `f`.

## Control Flow
Compilation emits both an import-pointer-like symbol and a call reference; linker tests can exercise MinGW/COFF import alias behavior.

## Dependencies
Depends on LLVM IR and COFF symbol lowering.

## Integration Points
Often used with `alpha.ll`/`beta.ll` style import-export tests.

## Risks
The `__imp_` prefix has special COFF import semantics; changing it removes the behavior under test.

## Test/Build Signals
Signals include IR compilation and linker checks for import resolution or startup calls.
