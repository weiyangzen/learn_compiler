# Research: sources/llvm-project/lld/test/ELF/linkorder-err2.s

## Purpose
Verifies ld.lld handling of ELF SHF_LINK_ORDER sections, including ordering, orphan placement, and diagnostics for invalid linked sections.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Target triples/features: `x86_64-pc-linux`.
- Section constructs include `.section .foo,"aM",@progbits,8`, `.section .bar,"ao",@progbits,.foo,unique,1`, `.section .bar,"ao",@progbits,.foo,unique,2`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; not ld.lld %t.o -o /dev/null 2>&1 | FileCheck %s`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `FileCheck`.

## Integration points
- Integrates with ELF input-section classification, `SHF_LINK_ORDER` validation, and final section ordering.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- `SHF_LINK_ORDER` tests are fragile around orphan section ordering and section index/link fields; diagnostics should remain explicit to avoid crash regressions.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 2 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- Diagnostic signal includes expected failure, error, or warning output.
