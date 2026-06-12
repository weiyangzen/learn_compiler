# Research: sources/llvm-project/lldb/test/Shell/Commands/command-disassemble-riscv32-bytes.s

## Purpose
Verifies RISC-V disassembly with byte display and a Python disassembly filter. It is part of the LLDB shell-test corpus and has 37 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
Assembly labels/directives include labels `main` and target-specific instructions embedded directly in the source. Test harness commands referenced locally: `llvm-mc`, `FileCheck`.

## Control Flow
The lit flow follows the local `RUN` lines: llvm-mc -filetype=obj -mattr=+c --triple=riscv32-unknown-unknown %s -o %t; %lldb -b %t "-o" "disassemble -b -n main" | FileCheck %s; %lldb -b %t -o "command script import %S/../../../examples/python/filter_disasm.py" -o "fdis set %python %S/Inputs/dis_filt.py" -o "fdis -n main" | FileCheck --check-prefix=FILTER %s. Later commands feed LLDB or `lldb-test` output into `FileCheck` prefixes to validate behavior.

## Dependencies
LLDB command interpreter and relevant plugins; LLVM `FileCheck`; LLVM assembler `llvm-mc`; Python scripting support in LLDB; lit features riscv; python.

## Integration Points
Integrates with LLDB command-shell coverage, especially command parsing, scripted commands, disassembly, image lookup, source listing, and module section display.

## Risks
Instruction encoding, target feature availability, or disassembler formatting changes can make output differ across architectures. lit feature gates must stay aligned with tool availability, or the test can run on unsupported builders.

## Test and Build Signals
Local build/test signal comes from 3 `RUN` directive(s). Observed `FileCheck` prefixes/check labels include `FILTER`, `CHECK`, `CHECK-NEXT`. lit constraints: REQUIRES: riscv; REQUIRES: python.
