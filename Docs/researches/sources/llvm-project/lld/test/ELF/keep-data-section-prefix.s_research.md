# Research: sources/llvm-project/lld/test/ELF/keep-data-section-prefix.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/keep-data-section-prefix.s`. The file provides LLD ELF regression coverage encoded as a lit assembly test. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`.
- ELF sections or YAML records visible here: `.data`, `.data.rel.ro.hot`, `.data.rel.ro`, `.data.rel.ro.split`, `.data.rel.ro.unlikely`, `.bss`.
- Symbols, labels, and externally named data: `_start`.
- Assembly or script constructs: `.data.rel.ro.hot`, `.data.rel.ro`, `.data.rel.ro.unlikely`, `.globl`, `.section`, `.space`, `SECTIONS`, `INSERT`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 12 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o`; `ld.lld -z keep-data-section-prefix -T x.lds a.o -o out1`; `llvm-readelf -l out1 | FileCheck --check-prefixes=SEG,LS %s`. The file also carries 11 check/diagnostic directive(s), starting with `CHECK: error: section: .relro_padding is not contiguous with other relro sections`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.data`, `.data.rel.ro.hot`, `.data.rel.ro`, `.data.rel.ro.split`, `.data.rel.ro.unlikely`, `.bss`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Negative-test integration: malformed or unsupported ELF input is routed through LLD diagnostics and checked by lit/FileCheck.
- RUN pipeline integration uses 12 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 89 line(s).
- Direct lit RUN lines: 12.
- Check/diagnostic directives: 11.
- Declared lit gates: REQUIRES: x86.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
