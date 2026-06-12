# Research: sources/llvm-project/lld/test/COFF/deploadflag-cfg-short.s

## Purpose
Tests dependent-load flag propagation through load config data. The local signals point at targets x86_64-windows-msvc. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `_load_config_used`. Sections touched include `.rdata`. Important command-line surface includes `-triple`, `-filetype`, `-o`, `-out:%t.dll`, `-dll`, `-noentry`, `-nodefaultlib`, `-dependentloadflag:0x800`.

## Control Flow
The lit script has 2 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `llvm-mc`, `lld-link`, `FileCheck`, `sed`. The first pipeline starts with `llvm-mc -triple x86_64-windows-msvc -filetype=obj %s -o %t.obj`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `llvm-mc`, `lld-link`, `FileCheck`, `sed`. Target triples/machines observed: `x86_64-windows-msvc`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output.

## Risks
The checks are intentionally precise; harmless formatting changes in diagnostics, dumps, or map files can still require FileCheck updates.

## Test/Build Signals
Source size: 12 lines. Inline test signals: 2 `RUN:` line(s) and 1 check line(s). A representative assertion is `# CHECK: lld-link: warning: '_load_config_used' structure too small to include DependentLoadFlags`.
