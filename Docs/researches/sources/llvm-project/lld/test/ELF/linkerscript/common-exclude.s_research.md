# Research: sources/llvm-project/lld/test/ELF/linkerscript/common-exclude.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/common-exclude.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: none visible in this source file.
- Symbols, labels, and externally named data: `_start`, `common_multiple`, `common_uniq_0`.
- Assembly or script constructs: `.globl`, `.comm`, `SECTIONS`, `EXCLUDE_FILE`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 6 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %tfile0.o`; `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/common-filespec1.s -o %tfile1.o`; `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/common-filespec2.s -o %tfile2.o`; `echo "SECTIONS { .common.incl : { *(EXCLUDE_FILE (*file2.o) COMMON) } .common.excl : { *(COMMON) } }" > %t.script`. The file also carries 68 check/diagnostic directive(s), starting with `CHECK:       Section {`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 6 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 86 line(s).
- Direct lit RUN lines: 6.
- Check/diagnostic directives: 68.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
