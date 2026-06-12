# Research: sources/llvm-project/lld/test/ELF/linkerscript/absolute.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/absolute.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- ELF sections or YAML records visible here: `.text`.
- Symbols, labels, and externally named data: `_start`, `foo`.
- Assembly or script constructs: `.text`, `.globl`, `.global`, `SECTIONS`, `PROVIDE`, `ADDR`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 8 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; `echo "SECTIONS { foo = ABSOLUTE(.) + 1; };" > %t.script`; `ld.lld -o %t --script %t.script %t.o`; `llvm-readobj --symbols %t | FileCheck %s`. The file also carries 16 check/diagnostic directive(s), starting with `CHECK:        Name: foo`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.text`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 8 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 35 line(s).
- Direct lit RUN lines: 8.
- Check/diagnostic directives: 16.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
