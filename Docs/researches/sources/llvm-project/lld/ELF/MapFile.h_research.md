# Research: sources/llvm-project/lld/ELF/MapFile.h

## Purpose
`MapFile.h` declares the ELF linker's map and cross-reference report entry point. It exposes a single function that emits `-Map` layout output and `--cref` cross-reference output after layout has assigned sections and symbols.

## Important APIs/Data Structures
- `void writeMapAndCref(Ctx &)` is the only public API. It inspects linker context options to decide whether a map file or cross-reference table should be emitted.
- `Ctx` is forward-declared and supplies output options, symbols, files, script commands, and output sections in the implementation.

## Control Flow
Callers invoke `writeMapAndCref` late in the link, after section layout and symbol values are known. If neither map output nor cross-reference output is requested, it returns immediately. Otherwise the implementation opens the configured auxiliary output and writes the requested reports.

## Dependencies
The header has minimal dependencies: it only forward-declares `Ctx` in `lld::elf`. The implementation depends on input files, linker scripts, output sections, symbols, and synthetic sections.

## Integration Points
The function is integrated with the final writer/reporting phase. It consumes layout information produced by linker scripts and output section assignment, and symbol ownership from parsed input files and the symbol table.

## Risks
Because the public API is intentionally small, correctness depends on the call site invoking it after all layout values are stable. Invoking it too early would produce zero or stale VMAs, LMAs, section sizes, or symbol addresses.

## Test/Build Signals
Signals include `-Map` tests, `--cref` tests, scripts with symbol assignments and byte commands, `.eh_frame` map output tests, and output-to-stdout or auxiliary-file open error tests.
