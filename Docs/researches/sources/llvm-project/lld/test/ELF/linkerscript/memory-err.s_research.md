# Research: sources/llvm-project/lld/test/ELF/linkerscript/memory-err.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/memory-err.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.data`.
- Symbols, labels, and externally named data: none visible in this source file.
- Assembly or script constructs: `.data`, `.zero`, `SECTIONS`, `MEMORY`, `AT`.
- Relocation or architecture-specific data: relocations `R_DOT`; architectures `x86_64`.

## Control Flow
The lit control flow has 37 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; `echo 'MEMORY { ram (rwx) : XYZ = 0x8000 } }' > %t.script`; `not ld.lld -o /dev/null -T %t.script %t.o 2>&1 | FileCheck --check-prefix=ERR1 %s`; `echo 'MEMORY { ram (rwx) : ORIGIN = 0x8000, XYZ = 256K } }' > %t.script`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.data`.
- ELF relocation handling for `R_DOT`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 37 command(s) and temporary `%t` outputs.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 81 line(s).
- Direct lit RUN lines: 37.
- Check/diagnostic directives: 0.
- Declared lit gates: REQUIRES: x86.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
