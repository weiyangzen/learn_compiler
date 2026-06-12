# Research: sources/llvm-project/lld/test/ELF/linkerscript/discard-group.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/discard-group.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.text._start`, `.note._start`.
- Symbols, labels, and externally named data: `_start`.
- Assembly or script constructs: `.section`, `.globl`, `.fnstart`, `.cantunwind`, `.fnend`, `.byte`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `ARM`.

## Control Flow
The lit control flow has 7 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=armv7a-none-linux-gnueabi %s -o %t.o`; `echo 'SECTIONS { /DISCARD/ : { *(.ARM.exidx*) }}' > %t.noarm.script`; `ld.lld %t.o --gc-sections -T %t.noarm.script -o %t.noarm`; `llvm-readobj -S %t.noarm | FileCheck %s --check-prefix=NOARM --implicit-check-not='Name: .ARM.exidx'`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.text._start`, `.note._start`.
- target backend conventions for ARM.
- lit constraints: REQUIRES: arm.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 7 command(s) and temporary `%t` outputs.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 33 line(s).
- Direct lit RUN lines: 7.
- Check/diagnostic directives: 0.
- Declared lit gates: REQUIRES: arm.
- Validate through the LLVM lit test named by this source path.
