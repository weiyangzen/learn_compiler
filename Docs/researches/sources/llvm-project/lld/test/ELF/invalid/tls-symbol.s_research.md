# Research: sources/llvm-project/lld/test/ELF/invalid/tls-symbol.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/invalid/tls-symbol.s`. The file provides invalid ELF input diagnostics. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `ld.lld`, `yaml2obj`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: none visible in this source file.
- Symbols, labels, and externally named data: `FileHeader`, `Class`, `Data`, `Type`, `Machine`, `Sections`, `Flags`, `Content`, `Symbols`, `Section`; plus 1 more.
- Assembly or script constructs: none visible in this source file.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 2 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `yaml2obj %s -o %t.o`; `not ld.lld %t.o -o /dev/null 2>&1 | FileCheck %s`. The file also carries 1 check/diagnostic directive(s), starting with `CHECK: error: {{.*}}.o has an STT_TLS symbol but doesn't have a PT_TLS segment`.

## Dependencies
- LLVM lit substitutions and tools: `ld.lld`, `yaml2obj`, `FileCheck`, `not`.
- target backend conventions for x86_64.

## Integration Points
- Negative-test integration: malformed or unsupported ELF input is routed through LLD diagnostics and checked by lit/FileCheck.
- RUN pipeline integration uses 2 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 24 line(s).
- Direct lit RUN lines: 2.
- Check/diagnostic directives: 1.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
