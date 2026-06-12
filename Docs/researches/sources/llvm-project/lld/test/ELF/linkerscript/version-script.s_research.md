# Research: sources/llvm-project/lld/test/ELF/linkerscript/version-script.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/version-script.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.text`.
- Symbols, labels, and externally named data: `und`, `foo`.
- Assembly or script constructs: `.global`, `.text`, `.globl`, `.type`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 14 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; `echo "bar = foo; VERSION { V { global: foo; bar; local: *; }; }" > %t.script`; `ld.lld -T %t.script -shared --no-undefined-version %t.o -o %t.so`; `llvm-readobj -V %t.so | FileCheck %s`. The file also carries 19 check/diagnostic directive(s), starting with `CHECK:      VersionSymbols [`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.text`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 14 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 58 line(s).
- Direct lit RUN lines: 14.
- Check/diagnostic directives: 19.
- Declared lit gates: REQUIRES: x86.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
