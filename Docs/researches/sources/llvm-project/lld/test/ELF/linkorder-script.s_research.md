# Research: sources/llvm-project/lld/test/ELF/linkorder-script.s

## Purpose
Verifies ld.lld handling of ELF SHF_LINK_ORDER sections, including ordering, orphan placement, and diagnostics for invalid linked sections.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- Target triples/features: `x86_64`.
- Section constructs include `.text : { *(.text) } \`, `.text.1 0x80000200 : AT(0x1000) { *(.text.1) } \`, `.text.2 0x80000100 : AT(0x2000) { *(.text.2) } \`, `.section .text.1, "ax", %progbits`, `.section .text.2, "ax", %progbits`, `.section .linkorder.1, "ao", %progbits, .text.1`, `.section .linkorder.2, "ao", %progbits, .text.2`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-mc --triple=x86_64 -filetype=obj %s -o %t.o; echo "SECTIONS { \; . = 0x80000000; \`. The file contains 10 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration points
- Integrates with ELF input-section classification, `SHF_LINK_ORDER` validation, and final section ordering.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- `SHF_LINK_ORDER` tests are fragile around orphan section ordering and section index/link fields; diagnostics should remain explicit to avoid crash regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 10 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- Diagnostic signal includes expected failure, error, or warning output.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
