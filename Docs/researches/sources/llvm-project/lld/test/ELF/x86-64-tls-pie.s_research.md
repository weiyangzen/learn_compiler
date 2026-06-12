# Research: sources/llvm-project/lld/test/ELF/x86-64-tls-pie.s

## Purpose
- Regression coverage for TLS relocation handling in PIE links with linker options `-pie`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
- Linker options under test include: `-pie`.
- Source-level symbols/directives include: `_start`, `i`.
- Section or segment structures referenced include: `.section	.tbss.i,"awT",@nobits`, `.tbss`.
- Relocation names asserted or exercised include: `R_X86_64_TPOFF32`, `R_X86_64_GOTTPOFF`, `R_X86_64_TPOFF64`.
- FileCheck assertion families include: `RELOCS`, `DIS`, `RELOCS-NEXT`, `DIS-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-cloudabi %s -o %t1.o` | `ld.lld -pie %t1.o -o %t` | `llvm-readobj -r %t | FileCheck --check-prefix=RELOCS %s` | `llvm-objdump -d --no-show-raw-insn --no-print-imm-hex --no-leading-addr %t1.o | FileCheck --check-prefix=DIS %s`.

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- TLS relaxations are ABI-sensitive; choosing the wrong model or relocation can link successfully but fail at runtime.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `RELOCS`, `DIS`, `RELOCS-NEXT`, `DIS-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_TPOFF32`, `R_X86_64_GOTTPOFF`, `R_X86_64_TPOFF64`.
