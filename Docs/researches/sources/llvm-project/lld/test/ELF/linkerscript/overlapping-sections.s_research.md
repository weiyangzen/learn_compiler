# Research: sources/llvm-project/lld/test/ELF/linkerscript/overlapping-sections.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/overlapping-sections.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.first_sec`, `.second_sec`.
- Symbols, labels, and externally named data: none visible in this source file.
- Assembly or script constructs: `.section`, `.rept`, `.byte`, `.endr`, `SECTIONS`, `AT`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 25 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; `echo "SECTIONS { \`; `.sec1 0x8000 : AT(0x8000) { sec1_start = .; *(.first_sec) sec1_end = .;} \`; `.sec2 0x8800 : AT(0x8080) { sec2_start = .; *(.second_sec) sec2_end = .;} \`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.first_sec`, `.second_sec`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 25 command(s) and temporary `%t` outputs.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 113 line(s).
- Direct lit RUN lines: 25.
- Check/diagnostic directives: 0.
- Declared lit gates: REQUIRES: x86.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
