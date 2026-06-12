# Research: sources/llvm-project/lld/test/ELF/linkerscript/arm-exidx-discard.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/arm-exidx-discard.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- ELF sections or YAML records visible here: none visible in this source file.
- Symbols, labels, and externally named data: `__entrypoint`.
- Assembly or script constructs: `.globl`, `.fnstart`, `.save`, `.setfp`, `.fnend`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `ARM`.

## Control Flow
The lit control flow has 4 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple arm-gnu-linux-eabi -mcpu cortex-a7 -arm-add-build-attributes %s -o %t.o`; `echo "ENTRY(__entrypoint) SECTIONS { . = 0x10000; .text : { *(.text .text.*) } /DISCARD/ : { *(.ARM.exidx*) *(.gnu.linko`; `ld.lld -T %t.script %t.o -o %t.elf`; `llvm-readobj --sections %t.elf | FileCheck %s`. The file also carries 2 check/diagnostic directive(s), starting with `CHECK-NOT: .ARM.exidx`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- target backend conventions for ARM.
- lit constraints: REQUIRES: arm.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 4 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 17 line(s).
- Direct lit RUN lines: 4.
- Check/diagnostic directives: 2.
- Declared lit gates: REQUIRES: arm.
- Validate through the LLVM lit test named by this source path.
