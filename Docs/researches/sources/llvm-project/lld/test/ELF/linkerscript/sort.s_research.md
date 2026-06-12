# Research: sources/llvm-project/lld/test/ELF/linkerscript/sort.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/sort.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.aaa.5`, `.aaa.1`, `.aaa.3`, `.aaa.2`, `.aaa.4`.
- Symbols, labels, and externally named data: `_start`.
- Assembly or script constructs: `.global`, `.section`, `.align`, `.quad`, `SECTIONS`, `KEEP`, `SORT`, `SORT_BY_NAME`, `SORT_BY_ALIGNMENT`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 38 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o`; `llvm-mc -filetype=obj -triple=x86_64-unknown-linux \`; `%p/Inputs/sort.s -o %t2.o`; `echo "SECTIONS { .aaa : { *(.aaa.*) } }" > %t1.script`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.aaa.5`, `.aaa.1`, `.aaa.3`, `.aaa.2`, `.aaa.4`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 38 command(s) and temporary `%t` outputs.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 120 line(s).
- Direct lit RUN lines: 38.
- Check/diagnostic directives: 0.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
