# Research: sources/linux/tools/objtool/include/objtool/disas.h

## Purpose
Declares objtool disassembly support used for diagnostics and tracing, with fallback no-op implementations when libopcodes/disassembly support is unavailable.

## Important APIs/Data Structures
- Opaque `struct disas_context` owns disassembly state for an objtool file.
- `disas_context_create()`/`disas_context_destroy()` manage that context.
- `disas_info_init()`, `disas_insn()`, and `disas_result()` provide lower-level disassembly operations.
- `disas_print_info()` and `disas_print_insn()` format instruction-aware diagnostics.
- `disas_alt_name()` and `disas_alt_type_name()` describe alternatives for trace output.

## Control Flow
When `DISAS` is defined, callers create a context, initialize disassembly metadata, and print or inspect decoded instructions. Without `DISAS`, creation warns once that libopcodes support is missing and all other functions return inert values.

## Dependencies
The active path depends on external disassembler types and objtool instruction structures. The fallback path includes `objtool/warn.h` to report missing support.

## Integration Points
Used by warning backtraces, trace macros, and any command that wants instruction text in output. `trace.h` directly calls the print and alternative-name functions when tracing is compiled in.

## Risks
Fallback APIs return `NULL` or `(size_t)-1`; callers must tolerate missing disassembly. Trace macros depend on valid strings from `disas_alt_name()` and free them in the active path.

## Test/Build Signals
Builds with `DISAS` should link against the configured disassembler library and show instruction text in verbose/backtrace output. Builds without it should still compile and emit the rebuild warning if disassembly is requested.
