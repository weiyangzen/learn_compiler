# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_libcdep.cpp

## Purpose
Implements libc-dependent symbolizer singleton initialization, token parsers, module lookup/refresh, external llvm-symbolizer protocol, and symbolizer subprocess I/O.

## Important APIs/Data Structures
- `ExtractToken`, `ExtractInt`, `ExtractUptr`, and `ExtractTokenUpToDelimiter` allocate parsed fields.
- `Symbolizer::SymbolizePC/Data/Frame`, `Demangle`, `Flush`, and module lookup methods implement the public API.
- `LLVMSymbolizerProcess` defines llvm-symbolizer argv and output completion.
- `LLVMSymbolizer` formats `CODE`, `DATA`, and `FRAME` commands.
- `SymbolizerProcess` handles restarts, pipes, reads, and writes.

## Control Flow
Symbolization locks the symbolizer, finds the containing module, pre-fills module info, then tries tools under `SymbolizerScope`. Module lookup refreshes module lists lazily and retries when dlopen/dlclose interceptors are unavailable. LLVM symbolizer commands include optional architecture suffix; responses are parsed into linked inline frames, global info, or locals. Subprocess communication restarts up to a fixed limit and blocks self-execution.

## Dependencies
Depends on internal allocator, platform init, file/process wrappers, common flags, module lists, and external `llvm-symbolizer` behavior.

## Integration Points
This file is the main runtime path used by stacktrace printing and public symbolization interfaces on non-markup builds.

## Risks
Malformed symbolizer output can trip `CHECK`s or produce empty fields. Pipe reads rely on the child writing a blank-line terminator. Starting the same binary as symbolizer is blocked to avoid recursion. Module refresh and fallback module search are linear.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should run with valid, missing, and crashing external symbolizers; cover Windows-style paths with colons; parse inline frames and frame-local output; and verify module refresh after dynamic loading.
