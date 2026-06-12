# Research: sources/llvm-project/lldb/test/Shell/Commands/command-disassemble-process.yaml

## Purpose
Checks disassembly against a core-backed process and limits around large functions or bad addresses. It is part of the LLDB shell-test corpus and has 143 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
YAML object kind: `ELF`. Key records include sections/names none found and type tags `ET_EXEC`, `SHT_PROGBITS`, `SHT_NOTE`, `STT_FUNC`. Program-header records model load segments, TLS, interpreter, dynamic, or note data as relevant to the test. Minidump `Streams` records model thread, module, memory, exception, or system-info data for LLDB core loading. Test harness commands referenced locally: `yaml2obj`, `FileCheck`.

## Control Flow
The lit flow follows the local `RUN` lines: mkdir -p %t.dir; yaml2obj --docnum=1 -DMAIN_SIZE=8 %s -o %t.dir/command-disassemble-process.exe; yaml2obj --docnum=1 -DMAIN_SIZE=8000 %s -o %t.dir/command-disassemble-process.big.exe. Later commands feed LLDB or `lldb-test` output into `FileCheck` prefixes to validate behavior.

## Dependencies
LLVM `yaml2obj` schema support for ELF, Mach-O, COFF, or minidump documents; LLDB command interpreter and relevant plugins; LLVM `FileCheck`; lit features x86.

## Integration Points
Integrates with LLDB command-shell coverage, especially command parsing, scripted commands, disassembly, image lookup, source listing, and module section display.

## Risks
Small address, size, alignment, UUID, or section-name changes can invalidate exact `FileCheck` expectations or alter LLDB plugin selection. lit feature gates must stay aligned with tool availability, or the test can run on unsupported builders.

## Test and Build Signals
Local build/test signal comes from 15 `RUN` directive(s). Observed `FileCheck` prefixes/check labels include `BIG`, `INVALID`, `CHECK`, `CHECK-NEXT`. lit constraints: REQUIRES: x86.
