# Research: sources/llvm-project/lld/test/COFF/autoimport-debug.s

## Purpose
Tests mingw automatic import rewriting for code, data, debug, gc, and warning cases. The local signals point at MinGW auto-import; targets x86_64-windows-gnu. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `main`, `DllMainCRTStartup`, `variable`. Sections touched include `.rdata$.refptr.variable`, `.debug_info`. Important command-line surface includes `-runtime-pseudo-reloc:no`, `-triple`, `-filetype`, `-o`, `-out:%t.dir/lib.dll`, `-dll`, `-lldmingw`, `-implib:%t.dir/lib.lib`, `-out:%t.dir/main.exe`, `-entry:main`; plus 2 more.

## Control Flow
The lit script has 5 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `split-file`, `llvm-mc`, `lld-link`, `cat`. The first pipeline starts with `split-file %s %t.dir`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `split-file`, `llvm-mc`, `lld-link`, `cat`. Target triples/machines observed: `x86_64-windows-gnu`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. MinGW mode is part of the contract, especially for decoration, auto-export, and runtime-section conventions.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly. Debug-data tests can fail from record layout or path normalization changes even when linked code is otherwise valid. Import/export behavior depends on decoration, MinGW/MSVC mode, and archive extraction order.

## Test/Build Signals
Source size: 43 lines. Inline test signals: 5 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
