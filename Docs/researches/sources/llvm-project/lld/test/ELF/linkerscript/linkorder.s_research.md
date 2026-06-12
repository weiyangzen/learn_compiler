# Research: sources/llvm-project/lld/test/ELF/linkerscript/linkorder.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/linkorder.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- ELF sections or YAML records visible here: `.ro`, `.text.bar`, `.text.foo`, `.rodata.foo`, `.rodata.bar`.
- Symbols, labels, and externally named data: `_start`.
- Assembly or script constructs: `.global`, `.section`, `.byte`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 21 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; `echo 'SECTIONS { .rodata : {BYTE(0) *(.rodata*) BYTE(4)} \`; `.text : {*(.text.bar) *(.text.foo)} }' > %t.lds`; `ld.lld -T %t.lds %t.o -o %t`. The file also carries 24 check/diagnostic directive(s), starting with `CHECK:      [ 1] .rodata   {{.*}} AL 3`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.ro`, `.text.bar`, `.text.foo`, `.rodata.foo`, `.rodata.bar`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 21 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 83 line(s).
- Direct lit RUN lines: 21.
- Check/diagnostic directives: 24.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
