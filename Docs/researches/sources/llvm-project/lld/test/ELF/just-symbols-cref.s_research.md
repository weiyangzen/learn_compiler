# Research: sources/llvm-project/lld/test/ELF/just-symbols-cref.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/just-symbols-cref.s`. The file provides `--just-symbols` symbol import behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `FileCheck`.
- ELF sections or YAML records visible here: `.data`.
- Symbols, labels, and externally named data: `foo`, `bar`.
- Assembly or script constructs: `.globl`, `.section`, `.type`, `.size`, `.zero`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 3 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o`; `ld.lld %t.o -o %t1.exe --image-base=0x10000 -Ttext=0x10000`; `ld.lld --just-symbols=%t1.exe -o %t2.exe --cref | FileCheck %s`. The file also carries 3 check/diagnostic directive(s), starting with `CHECK:      Symbol      File`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `FileCheck`.
- ELF section model for `.data`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- ELF test integration: source is assembled or linked, then inspected through LLVM readers, disassemblers, or symbol tools.
- RUN pipeline integration uses 3 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 20 line(s).
- Direct lit RUN lines: 3.
- Check/diagnostic directives: 3.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
