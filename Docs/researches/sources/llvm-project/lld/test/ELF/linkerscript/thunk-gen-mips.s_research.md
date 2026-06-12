# Research: sources/llvm-project/lld/test/ELF/linkerscript/thunk-gen-mips.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/thunk-gen-mips.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.text`.
- Symbols, labels, and externally named data: `_start`, `too_far`.
- Assembly or script constructs: `.ifdef`, `.global`, `.endif`, `.text`, `.abicalls`, `.set`, `.globl`, `.ent`, `.end`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `MIPS`.

## Control Flow
The lit control flow has 12 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -defsym=MAIN=1 -triple=mips-unknown-freebsd %s -o %t`; `llvm-mc -filetype=obj -defsym=TARGET=1 -triple=mips-unknown-freebsd %s -o %t1`; `echo 'SECTIONS { \`; `.text : { \`. The file also carries 4 check/diagnostic directive(s), starting with `CHECK: SYMBOL TABLE:`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.text`.
- target backend conventions for MIPS.
- lit constraints: REQUIRES: mips.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 12 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 40 line(s).
- Direct lit RUN lines: 12.
- Check/diagnostic directives: 4.
- Declared lit gates: REQUIRES: mips.
- Validate through the LLVM lit test named by this source path.
