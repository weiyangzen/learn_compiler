# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_dbghelp.h

## Purpose
This Windows-only header declares lazy-loaded `dbghelp.dll` entry points for the sanitizer symbolizer and stack walker. It avoids binding the runtime directly to the import library at compile time.

## Important APIs/Data Structures
The header exposes `extern` function pointers for `StackWalk64`, `SymCleanup`, `SymFromAddr`, `SymFunctionTableAccess64`, `SymGetLineFromAddr64`, `SymGetModuleBase64`, `SymGetSearchPathW`, `SymInitialize`, `SymSetOptions`, `SymSetSearchPathW`, and `UnDecorateSymbolName`.

## Control Flow
The header itself has no control flow. Another translation unit is expected to load `dbghelp.dll`, populate these pointers, and have callers guard their use appropriately.

## Dependencies
It requires Windows headers (`windows.h`, `dbghelp.h`) and errors out at compile time on non-Windows platforms.

## Integration Points
Symbolization and stack-walking code in the Windows sanitizer runtime includes this header to share one declaration set for the late-bound `dbghelp` API surface.

## Risks
Because the functions are only declared as pointers here, all callers depend on correct initialization elsewhere. A missing or partial load path would show up as null function pointers rather than a link-time failure.

## Test/Build Signals
The `#error` for non-Windows builds is the main compile-time guard. Beyond that, successful inclusion and matching definitions of the extern pointers are the relevant build signals.
