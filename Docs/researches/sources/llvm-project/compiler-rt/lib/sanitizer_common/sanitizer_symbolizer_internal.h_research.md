# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_internal.h

## Purpose
Declares internal symbolizer tool interfaces, external-process communication support, and parsers shared by symbolizer implementations.

## Important APIs/Data Structures
- Token extraction helpers parse delimited strings and integers.
- `SymbolizerTool` is the fallback-chain interface for PC/data/frame symbolization and demangling.
- `SymbolizerProcess` manages a subprocess with pipes, restarts, reads, writes, and argv/environment customization.
- `LLVMSymbolizer` wraps an external `llvm-symbolizer` process.
- Parser declarations cover CODE, DATA, and FRAME outputs.

## Control Flow
`Symbolizer` calls each `SymbolizerTool` until one succeeds. `LLVMSymbolizer` formats a command, sends it through `SymbolizerProcess`, then parses the response into result structures. `SymbolizerProcess` starts or restarts the child as needed and reads until subclass-defined output termination.

## Dependencies
Depends on sanitizer file/process helpers, vectors, symbolizer public data structures, and platform subprocess implementations.

## Integration Points
Concrete tools such as libbacktrace, external llvm-symbolizer, Windows DbgHelp, and internal symbolizers implement this interface.

## Risks
The process protocol is line-oriented and assumes compatible symbolizer output. Restart limits and pipe handling must avoid hangs. Base virtual methods use `UNIMPLEMENTED` rather than pure virtuals.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should cover output parsing, subprocess restart on failure, invalid symbolizer path warnings, and fallback to later tools.
