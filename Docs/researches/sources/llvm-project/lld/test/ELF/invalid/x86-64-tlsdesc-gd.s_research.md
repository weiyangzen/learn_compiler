# Research: sources/llvm-project/lld/test/ELF/invalid/x86-64-tlsdesc-gd.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/invalid/x86-64-tlsdesc-gd.s`. The file provides invalid TLS descriptor relocation handling. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- ELF sections or YAML records visible here: none visible in this source file.
- Symbols, labels, and externally named data: none visible in this source file.
- Assembly or script constructs: `INPUT`.
- Relocation or architecture-specific data: relocations `R_X86_64_GOTPC32_TLSDESC`, `R_X86_64_CODE_4_GOTPC32_TLSDESC`; architectures `x86_64`.

## Control Flow
The lit control flow has 5 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; `echo '.tbss; .globl a; a:' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o`; `ld.lld -shared %t1.o -o %t1.so`; `not ld.lld %t.o %t1.o -o /dev/null 2>&1 | FileCheck -DINPUT=%t.o %s`. The file also carries 2 check/diagnostic directive(s), starting with `CHECK: error: [[INPUT]]:(.text+0x0): R_X86_64_GOTPC32_TLSDESC/R_X86_64_CODE_4_GOTPC32_TLSDESC must be used in leaq x@tlsdesc(%rip), %REG`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF relocation handling for `R_X86_64_GOTPC32_TLSDESC`, `R_X86_64_CODE_4_GOTPC32_TLSDESC`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Negative-test integration: malformed or unsupported ELF input is routed through LLD diagnostics and checked by lit/FileCheck.
- RUN pipeline integration uses 5 command(s) and temporary `%t` outputs.
- Observable contract is encoded in source-local check prefixes rather than external assertions.

## Risks
- Diagnostic text, failure ordering, and exact malformed-object offsets can be brittle when LLD validation changes.
- FileCheck patterns may depend on exact reader formatting or symbol/section ordering.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 20 line(s).
- Direct lit RUN lines: 5.
- Check/diagnostic directives: 2.
- Declared lit gates: REQUIRES: x86.
- Expected success signal may be a checked failure diagnostic rather than a successful link.
- Validate through the LLVM lit test named by this source path.
