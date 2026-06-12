# Research: sources/llvm-project/lldb/test/Shell/Commands/command-disassemble-cpu-features.yaml

## Purpose
Checks disassembly CPU and feature override handling for AArch64 Mach-O input. It is part of the LLDB shell-test corpus and has 230 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
YAML object kind: `mach-o`. Key records include sections/names ` `, `_`, `_mh_execute_header`, `main` and type tags none found. Test harness commands referenced locally: `yaml2obj`, `FileCheck`.

## Control Flow
The lit flow follows the local `RUN` lines: yaml2obj %s -o %t.out; %lldb %t.out -b -o "disassemble -c 1 --cpu 'apple-a16' -n main" | FileCheck %s --check-prefix SUPPORTED; %lldb %t.out -b -o "disassemble -c 1 --cpu 'apple-a11' -n main" | FileCheck %s --check-prefix UNSUPPORTED. Later commands feed LLDB or `lldb-test` output into `FileCheck` prefixes to validate behavior.

## Dependencies
LLVM `yaml2obj` schema support for ELF, Mach-O, COFF, or minidump documents; LLDB command interpreter and relevant plugins; LLVM `FileCheck`; lit features aarch64.

## Integration Points
Integrates with LLDB command-shell coverage, especially command parsing, scripted commands, disassembly, image lookup, source listing, and module section display.

## Risks
Small address, size, alignment, UUID, or section-name changes can invalidate exact `FileCheck` expectations or alter LLDB plugin selection. lit feature gates must stay aligned with tool availability, or the test can run on unsupported builders.

## Test and Build Signals
Local build/test signal comes from 7 `RUN` directive(s). lit constraints: REQUIRES: aarch64.
