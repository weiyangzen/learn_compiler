# Research: sources/llvm-project/lldb/test/Shell/Commands/command-disassemble.s

## Purpose
Broadly exercises LLDB `disassemble` command option combinations and error cases. It is part of the LLDB shell-test corpus and has 261 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
Assembly labels/directives include labels `foo`, `bar`, `very_long`, `_ZN2n15case1Ev`, `_ZN2n25case1Ev`, `_ZN2n15case2Ev`, `_ZN2n25case2Ev`, `_ZN2n15case3Ev`, `.L_ZN2n25case3Ev.__part.1`, `.L_ZN2n25case3Ev.__part.1_end`, `middle_of_case3`, `_ZN2n25case3Ev` and target-specific instructions embedded directly in the source. Test harness commands referenced locally: `llvm-mc`, `FileCheck`.

## Control Flow
The lit flow follows the local `RUN` lines: llvm-mc -filetype=obj -triple x86_64-pc-linux %s -o %t; %lldb %t -o "settings set interpreter.stop-command-source-on-error false" \; -o "settings set stop-disassembly-max-size 8000" \. Later commands feed LLDB or `lldb-test` output into `FileCheck` prefixes to validate behavior.

## Dependencies
LLDB command interpreter and relevant plugins; LLVM `FileCheck`; LLVM assembler `llvm-mc`; lit features x86.

## Integration Points
Integrates with LLDB command-shell coverage, especially command parsing, scripted commands, disassembly, image lookup, source listing, and module section display.

## Risks
Instruction encoding, target feature availability, or disassembler formatting changes can make output differ across architectures. lit feature gates must stay aligned with tool availability, or the test can run on unsupported builders.

## Test and Build Signals
Local build/test signal comes from 4 `RUN` directive(s). Observed `FileCheck` prefixes/check labels include `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`. lit constraints: REQUIRES: x86.
