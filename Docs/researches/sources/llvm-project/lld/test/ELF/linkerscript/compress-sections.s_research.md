# Research: sources/llvm-project/lld/test/ELF/linkerscript/compress-sections.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/compress-sections.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`.
- ELF sections or YAML records visible here: `nonalloc0`, `nonalloc1`, `str`, `.text`.
- Symbols, labels, and externally named data: `_start`.
- Assembly or script constructs: `.globl`, `.section`, `.balign`, `.quad`, `.space`, `.asciz`, `.fill`, `.byte`, `.text`, `SECTIONS`; plus 1 more.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 5 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o`; `ld.lld -T a.lds a.o --compress-sections nonalloc=zlib --compress-sections str=zlib -o out`; `llvm-readelf -SsXz -p str out | FileCheck %s`. The file also carries 9 check/diagnostic directive(s), starting with `CHECK:      Name     Type            Address   Off      Size     ES Flg  Lk Inf Al`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `nonalloc0`, `nonalloc1`, `str`, `.text`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86, zlib.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 5 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 66 line(s).
- Direct lit RUN lines: 5.
- Check/diagnostic directives: 9.
- Declared lit gates: REQUIRES: x86, zlib.
- Validate through the LLVM lit test named by this source path.
