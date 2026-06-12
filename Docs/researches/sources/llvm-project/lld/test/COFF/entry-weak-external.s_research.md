# Research: sources/llvm-project/lld/test/COFF/entry-weak-external.s

## Purpose
Covers weak external and weak-definition symbol resolution. The local signals point at weak externals; entry-point selection; targets x86_64-windows-msvc. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `default_entry`. Important command-line surface includes `-rf`, `-triple`, `-filetype`, `-o`, `-out:%t/entry-mangled.lib`, `-subsystem:console`, `-entry:entry`, `-out:%t/entry-weak-external.exe`, `-file-headers`, `/force:unresolved`; plus 2 more.

## Control Flow
The lit script has 10 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `split-file`, `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`, `sed`. The first pipeline starts with `rm -rf %t && split-file %s %t`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `split-file`, `llvm-mc`, `llvm-lib`, `lld-link`, `FileCheck`, `llvm-readobj`, `not`, `sed`. Target triples/machines observed: `x86_64-windows-msvc`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. Archive/import-library creation is part of the tested path.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates. Symbol resolution tests can regress when archive laziness, COMDAT selection, or weak alias precedence changes.

## Test/Build Signals
Source size: 41 lines. Inline test signals: 10 `RUN:` line(s) and 1 check line(s). A representative assertion is `# CHECK: AddressOfEntryPoint: 0x1000`.
