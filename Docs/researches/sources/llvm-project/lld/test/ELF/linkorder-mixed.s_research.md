# Research: sources/llvm-project/lld/test/ELF/linkorder-mixed.s

## Purpose
Verifies ld.lld handling of ELF SHF_LINK_ORDER sections, including ordering, orphan placement, and diagnostics for invalid linked sections.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Target triples/features: `x86_64`.
- Section constructs include `.text      {{.*}}`, `.section .text,"ax",@progbits,unique,0`, `.section .text,"ax",@progbits,unique,1`, `.section .linkorder,"ao",@progbits,0,unique,0`, `.section .linkorder,"ao",@progbits,.Ltext0`, `.section .linkorder,"ao",@progbits,.Ltext1`, `.section .linkorder,"a",@progbits`, `.section .ignore,"ao",@progbits,.Ltext1`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -o %t; llvm-readelf -S -x .linkorder %t | FileCheck %s`. The file contains 6 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration points
- Integrates with ELF input-section classification, `SHF_LINK_ORDER` validation, and final section ordering.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- `SHF_LINK_ORDER` tests are fragile around orphan section ordering and section index/link fields; diagnostics should remain explicit to avoid crash regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 6 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `CHECK1`, `CHECK1-NEXT`.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
