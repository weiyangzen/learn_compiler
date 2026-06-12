# Research: sources/llvm-project/lld/test/ELF/invalid-cie-reference.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/invalid-cie-reference.s`. The file provides malformed `.eh_frame` CIE/FDE length and reference diagnostics. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: `.eh_frame`.
- Symbols, labels, and externally named data: none visible in this source file.
- Assembly or script constructs: `.section`, `.long`, `.byte`, `.short`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 2 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t`; `not ld.lld %t -o /dev/null 2>&1 | FileCheck %s`. The file also carries 1 check/diagnostic directive(s), starting with `CHECK: error: {{.*}}:(.eh_frame): invalid CIE reference`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- ELF section model for `.eh_frame`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86; XFAIL: main-run-twice.

## Integration Points
- Negative-test integration: malformed or unsupported ELF input is routed through LLD diagnostics and checked by lit/FileCheck.
- RUN pipeline integration uses 2 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 34 line(s).
- Direct lit RUN lines: 2.
- Check/diagnostic directives: 1.
- Declared lit gates: REQUIRES: x86; XFAIL: main-run-twice.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
