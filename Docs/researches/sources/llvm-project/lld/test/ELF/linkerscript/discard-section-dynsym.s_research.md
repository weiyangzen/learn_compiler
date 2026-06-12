# Research: sources/llvm-project/lld/test/ELF/linkerscript/discard-section-dynsym.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/discard-section-dynsym.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`.
- ELF sections or YAML records visible here: `.data`.
- Symbols, labels, and externally named data: `foo`, `__libc_start_main`.
- Assembly or script constructs: `.data`, `.align`, `.quad`, `.globl`, `SECTIONS`.
- Relocation or architecture-specific data: relocations `R_AARCH64_RELATIVE`, `R_AARCH64_GLOB_DAT`; architectures none visible in this source file.

## Control Flow
The lit control flow has 10 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=aarch64 a.s -o a.o`; `llvm-mc -filetype=obj -triple=aarch64 c.s -o c.o`; `ld.lld -shared --version-script=c.ver c.o -o c.so`. The file also carries 9 check/diagnostic directive(s), starting with `CHECK:       [Nr] Name              Type            Address          Off    Size   ES Flg Lk Inf Al`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.data`.
- ELF relocation handling for `R_AARCH64_RELATIVE`, `R_AARCH64_GLOB_DAT`.
- lit constraints: REQUIRES: aarch64.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 10 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 43 line(s).
- Direct lit RUN lines: 10.
- Check/diagnostic directives: 9.
- Declared lit gates: REQUIRES: aarch64.
- Validate through the LLVM lit test named by this source path.
