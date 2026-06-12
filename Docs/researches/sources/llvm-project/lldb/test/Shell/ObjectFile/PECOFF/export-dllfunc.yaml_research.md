# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/PECOFF/export-dllfunc.yaml

## Purpose
UUID should not be empty if the module is built with debug info. DEPS: Showing 0 dependent module(s) It drives the LLDB shell-test path by running `yaml2obj %s -o %t.obj` and related commands. It covers export directory handling and symbol synthesis from PE export metadata.

## Important APIs/Data Structures
- YAML top-level records: `header, sections, symbols`.
- Architecture/header signal: `Machine:         IMAGE_FILE_MACHINE_AMD64`.
- Named records include `PECOFF header, .text, .rdata, .pdata, .data, .bss, .xdata, .drectve, .llvm_addrsig, @feat.00` and more.
- Symbol/export/debug names visible in the fixture include `Name: PECOFF header, Name: .text, Name: .rdata, Name: .pdata`.
- Test entry points are shell substitutions and tools such as `lld-link, lldb-test, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 4 `RUN` commands and 20 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.
- Lit gating lines constrain execution: `REQUIRES: lld`.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb-test`
- `lldb`
- `FileCheck`

## Integration Points
- Feeds LLDB ObjectFile support for PE/COFF, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.
- Platform or feature gating must stay aligned with the tools available in the lit environment.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t.obj` and the subsequent `RUN` lines execute.
- Embedded assertions look for 20 checked output lines, including `Plugin name: pe-coff`.
- Configuration signals: `REQUIRES: lld`.
