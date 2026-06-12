# Research: sources/llvm-project/lld/test/ELF/linkerscript/ppc32-got2.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/ppc32-got2.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `split-file`.
- ELF sections or YAML records visible here: `.rodata.cst4`, `.got2`, `.text`, `.rodata`.
- Symbols, labels, and externally named data: `_start`, `.L`, `f`.
- Assembly or script constructs: `.section`, `.long`, `.text`, `.globl`, `.L`, `.rodata`, `SECTIONS`.
- Relocation or architecture-specific data: relocations `R_PPC_JMP_SLOT`; architectures `PPC32`.

## Control Flow
The lit control flow has 6 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `rm -rf %t && split-file %s %t`; `llvm-mc -filetype=obj -triple=powerpc %t/a.s -o %t/a.o`; `llvm-mc -filetype=obj -triple=powerpc %t/b.s -o %t/b.o`; `ld.lld -shared -T %t/t %t/a.o %t/b.o -o %t/a.so`. The file also carries 11 check/diagnostic directive(s), starting with `CHECK:      <_start>:`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-readelf`, `FileCheck`, `split-file`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.rodata.cst4`, `.got2`, `.text`, `.rodata`.
- ELF relocation handling for `R_PPC_JMP_SLOT`.
- target backend conventions for PPC32.
- lit constraints: REQUIRES: ppc.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 6 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 59 line(s).
- Direct lit RUN lines: 6.
- Check/diagnostic directives: 11.
- Declared lit gates: REQUIRES: ppc.
- Validate through the LLVM lit test named by this source path.
