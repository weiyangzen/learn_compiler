# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_dbghelp.h

## Purpose
This Windows-only header declares sanitizer wrappers for lazily loaded `dbghelp.dll` functions used by Windows symbolization and stack walking.

## Important APIs/data structures
The exported declarations are function-pointer variables for `StackWalk64`, `SymCleanup`, `SymFromAddr`, `SymFunctionTableAccess64`, `SymGetLineFromAddr64`, `SymGetModuleBase64`, `SymGetSearchPathW`, `SymInitialize`, `SymSetOptions`, `SymSetSearchPathW`, and `UnDecorateSymbolName`.

## Control flow
There is no control flow in the header. Runtime code elsewhere initializes these pointers, then calls through them instead of directly linking against `dbghelp` entry points.

## Dependencies
The header requires `SANITIZER_WINDOWS`, defines `WIN32_LEAN_AND_MEAN`, and includes `<windows.h>` and `<dbghelp.h>`.

## Integration points
Windows symbolizer and unwinder code includes this header to access lazily resolved DbgHelp APIs without forcing direct eager imports.

## Risks
Including this header outside Windows is a hard preprocessor error. Consumers must ensure the function pointers are initialized before use, and the declared signatures must track DbgHelp headers.

## Test/build signals
Signals include Windows sanitizer builds, lazy DbgHelp initialization tests, symbolization tests resolving function names and line information, and stack walking tests.
