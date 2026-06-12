# Research: sources/llvm-project/lld/test/COFF/driver-opt.s

## Purpose
Tests `/driver` option defaults for pe driver images. The local signals point at general COFF linker behavior. This report is based only on the listed source file and treats neighboring fixtures only when the file names them in its own commands.

## Important APIs/Data Structures
Assembly symbols/directives include `header`, `sections`, `symbols`, `__ImageBase`, `main`, `mainCRTStartup`, `_NtProcessStartup`. Sections touched include `.text`, `__ImageBase`, `main`, `mainCRTStartup`, `_NtProcessStartup`. Important command-line surface includes `-p`, `-o`, `-f`, `/driver`, `-file-headers`, `-check-prefix`, `/driver:uponly`, `/driver:wdm`, `/driver:wdm,uponly`, `/driver:uponly,wdm`; plus 2 more.

## Control Flow
The lit script has 26 `RUN:` pipeline(s). They assemble or synthesize inputs, invoke lld-link, then inspect the result with `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`. The first pipeline starts with `mkdir -p %t.dir`. The test flow is therefore data-driven: create or assemble COFF/bitcode inputs, link them, and validate headers, symbols, sections, diagnostics, or disassembly according to the file-local assertions.

## Dependencies
Tool dependencies: `yaml2obj`, `lld-link`, `FileCheck`, `llvm-readobj`, `cat`.

## Integration Points
Integrates directly with LLVM lit as a COFF linker test file. The main integration point is the lld-link COFF driver command line and its PE/COFF output. yaml2obj bridges declarative COFF object data into binary test inputs.

## Risks
There are no inline FileCheck assertions in this file, so coverage depends on downstream tests using the fixture correctly.

## Test/Build Signals
Source size: 98 lines. Inline test signals: 26 `RUN:` line(s) and 0 check line(s). The test primarily relies on successful command completion or external command output checks.
