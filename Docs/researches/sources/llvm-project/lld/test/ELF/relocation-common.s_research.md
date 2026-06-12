# Research: sources/llvm-project/lld/test/ELF/relocation-common.s

## Purpose
This lit assembly test verifies ELF relocation handling; diagnostic/statistics printing for x86 ELF links.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 2 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`, `sym1`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld %t.o -o %t; llvm-objdump --no-print-imm-hex -t -d %t | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- coverage can drift if RUN lines and FileCheck prefixes stop matching the encoded scenario.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 2.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: 0000000000202164 g     O .bss   0000000000000004 sym1`.
