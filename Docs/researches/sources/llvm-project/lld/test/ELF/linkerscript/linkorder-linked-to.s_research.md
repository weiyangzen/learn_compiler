# Research: sources/llvm-project/lld/test/ELF/linkerscript/linkorder-linked-to.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/linkorder-linked-to.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.text.f1`, `.text.f2`, `foo`.
- Symbols, labels, and externally named data: none visible in this source file.
- Assembly or script constructs: `.section`, `.byte`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 15 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj --triple=x86_64 %s -o %t.o`; `ld.lld %t.o -o %t`; `llvm-readelf -S -x foo %t | FileCheck --check-prefixes=EXE,EXE-HEX %s`; `ld.lld %t.o -o %t.ro -r`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.text.f1`, `.text.f2`, `foo`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 15 command(s) and temporary `%t` outputs.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 74 line(s).
- Direct lit RUN lines: 15.
- Check/diagnostic directives: 0.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
