# Research: sources/llvm-project/compiler-rt/lib/builtins/ppc/DD.h

## Purpose
Defines the PowerPC double-double `long double` representation helper used by PowerPC quad and complex builtins.

## Important APIs/Data Structures
- functions: `local_fabs`, `high26bits`, `different_sign`.
- macros: `COMPILERRT_DD_HEADER`, `LOWORDER`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `../int_lib.h`.
- conditional compilation: `COMPILERRT_DD_HEADER`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- main risk is losing compatibility with compiler-emitted ABI expectations for this runtime component.

## Test/Build Signals
- source file size observed: 45 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
