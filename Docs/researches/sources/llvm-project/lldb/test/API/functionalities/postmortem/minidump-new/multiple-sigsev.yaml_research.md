# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/multiple-sigsev.yaml

## Purpose
Models a Linux minidump with multiple SIGSEGV exception streams so LLDB can define deterministic crash-thread selection and stop-reason behavior.

## Important APIs and Data Structures
The fixture declares streams `ThreadList`, `ModuleList`, `SystemInfo`, `Exception`, architecture `AMD64`, platform `Linux`, threads `0x1B4F23`, `0x1B6D22`, memory range starts `0x7FFFFFFFD348`, `0x7FFFF75FDE28`, modules `a.out`, and exception codes `0xB`.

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
