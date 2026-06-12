# Research: sources/llvm-project/lld/test/ELF/linkerscript/sort2.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/sort2.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- ELF sections or YAML records visible here: `.text`, `.foo.2`, `.foo.3`, `.foo.1`, `.a6`, `.a5`, `.a4`, `.bar.7`, `.bar.9`, `.bar.8`; plus 3 more.
- Symbols, labels, and externally named data: `_start`.
- Assembly or script constructs: `.text`, `.globl`, `.section`, `SECTIONS`, `EXCLUDE_FILE`, `SORT`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 11 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %tfile1.o`; `echo "SECTIONS { .abc : { *(SORT(.foo.*) .a* .a* SORT(.bar.*) .b*) } }" > %t1.script`; `ld.lld -o %t1 --script %t1.script %tfile1.o`; `llvm-readelf -x .abc %t1 | FileCheck %s`. The file also carries 4 check/diagnostic directive(s), starting with `CHECK:      Hex dump of section '.abc'`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.text`, `.foo.2`, `.foo.3`, `.foo.1`, `.a6`, `.a5`, `.a4`, `.bar.7`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 11 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 45 line(s).
- Direct lit RUN lines: 11.
- Check/diagnostic directives: 4.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
