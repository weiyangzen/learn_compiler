# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/linux-x86_64_mem64.yaml

## Purpose
Provides a YAML minidump fixture with `Memory64List` ranges so LLDB's minidump reader and writer tests can validate 64-bit memory-list parsing and memory availability.

## Important APIs and Data Structures
The fixture declares streams `SystemInfo`, `LinuxProcStatus`, `ThreadList`, `Memory64List`, architecture `AMD64`, platform `Linux`, threads `0x2896BB`, memory range starts `0x0`, `0x7FFF12A84030`, `0x00007fff12a87000`, `0x00007fff12a87018`, modules no module records, and exception codes no exception code records.

## Control Flow
The YAML is consumed by LLDB test tooling as declarative minidump input: stream records are serialized to a minidump, LLDB loads the resulting core, and tests query process, thread, module, exception, or memory-region state.

## Dependencies
The file depends on LLVM/LLDB minidump YAML schema names such as `SystemInfo`, `ThreadList`, `Exception`, `ModuleList`, `Memory64List`, `LinuxMaps`, `LinuxProcStatus`, and exact numeric addresses encoded in the fixture.

## Integration Points
Integration points are the postmortem minidump API tests and any helper that converts `!minidump` YAML into a binary core before loading it through `target.LoadCore`.

## Risks
Fixture risk is high around exact addresses, stream ordering, exception-code interpretation, UUID byte order, and empty-content memory ranges; small edits can change what LLDB reports for stop reason or memory validity.

## Test and Build Signals
Build signals are fixture conversion success and API tests that load the generated minidump, inspect stop reasons, modules, memory ranges, or process metadata.
