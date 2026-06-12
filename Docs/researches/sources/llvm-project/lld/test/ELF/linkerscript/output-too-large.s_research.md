# Research: sources/llvm-project/lld/test/ELF/linkerscript/output-too-large.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/output-too-large.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.data`, `.text`.
- Symbols, labels, and externally named data: `_start`.
- Assembly or script constructs: `.data`, `.byte`, `.text`, `.global`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`, `i386`.

## Control Flow
The lit control flow has 9 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=i686 %s -o %t1.o`; `echo "SECTIONS { .text : { . = 0xffffffff; *(.text*); } }" > %t1.script`; `not ld.lld --no-check-sections -T %t1.script %t1.o -o /dev/null 2>&1 | FileCheck %s`; `not ld.lld -T %t1.script %t1.o -M -o /dev/null 2>&1 | \`. The file also carries 8 check/diagnostic directive(s), starting with `CHECK: error: output file too large`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.data`, `.text`.
- target backend conventions for x86_64, i386.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 9 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 46 line(s).
- Direct lit RUN lines: 9.
- Check/diagnostic directives: 8.
- Declared lit gates: REQUIRES: x86.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
