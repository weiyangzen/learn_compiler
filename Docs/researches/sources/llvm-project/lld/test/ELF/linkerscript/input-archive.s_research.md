# Research: sources/llvm-project/lld/test/ELF/linkerscript/input-archive.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/input-archive.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-ar`, `FileCheck`.
- ELF sections or YAML records visible here: `.data`, `.data1`.
- Symbols, labels, and externally named data: none visible in this source file.
- Assembly or script constructs: `.data`, `.byte`, `.section`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 12 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `mkdir -p %t.dir`; `echo '.data; .byte 1' | llvm-mc -filetype=obj -triple=x86_64 - -o %t.dir/a.o`; `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.dir/b.o`; `rm -f %t.a`. The file also carries 6 check/diagnostic directive(s), starting with `CHECK:      Hex dump of section '.foo':`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-ar`, `FileCheck`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.data`, `.data1`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86; UNSUPPORTED: system-windows.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 12 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 32 line(s).
- Direct lit RUN lines: 12.
- Check/diagnostic directives: 6.
- Declared lit gates: REQUIRES: x86; UNSUPPORTED: system-windows.
- Validate through the LLVM lit test named by this source path.
