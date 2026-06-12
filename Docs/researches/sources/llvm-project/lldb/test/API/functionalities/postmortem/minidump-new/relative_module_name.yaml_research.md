# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/relative_module_name.yaml

## Purpose
Models a minidump module whose name is relative rather than absolute, testing that LLDB does not accidentally resolve it from the current working directory.

## Important APIs and Data Structures
The fixture declares streams `SystemInfo`, `ModuleList`, architecture `AMD64`, platform `Linux`, threads no explicit thread ids, memory range starts no explicit memory ranges, modules `file-with-a-name-unlikely-to-exist-in-the-current-directory.so`, and exception codes no exception code records.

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
