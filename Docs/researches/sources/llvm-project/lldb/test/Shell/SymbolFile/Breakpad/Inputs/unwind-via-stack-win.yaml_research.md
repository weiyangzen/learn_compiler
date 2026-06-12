# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/Inputs/unwind-via-stack-win.yaml

## Purpose
This minidump YAML fixture represents a Windows x86 process for testing Breakpad-based stack unwinding.

## Important APIs/Data Structures
The file defines a `ThreadList` with x86 context bytes and stack memory, a `ModuleList` containing `unwind-via-stack-win.exe` and `kernel32.dll`, a `MemoryList`, a `MemoryInfoList`, `SystemInfo` with `Win32NT`, and `MiscInfo`.

## Control Flow
There is no source-level control flow. LLDB loads the dump, matches modules by CodeView records, reads stack memory, applies Breakpad unwind/return-address search data, and emits a Windows-style backtrace.

## Dependencies
It depends on minidump YAML support, LLDB's Windows x86 minidump register decoding, CodeView module matching, and companion Breakpad symbol files.

## Integration Points
It integrates with Breakpad unwind tests for Windows targets, especially code paths that use stack scanning and module memory information to validate return addresses.

## Risks
The fixture uses raw encoded contexts and stack bytes, so it is sensitive to address, image base, and architecture changes. The presence of `MemoryInfoList` affects whether return-address candidates are accepted.

## Test and Build Signals
Successful use produces a deterministic backtrace through the executable and `kernel32.dll`. Incorrect module matching or memory classification usually changes frame count or frame addresses.
