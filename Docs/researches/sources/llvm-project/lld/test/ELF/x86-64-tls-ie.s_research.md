# Research: sources/llvm-project/lld/test/ELF/x86-64-tls-ie.s

## Purpose
- Regression coverage for TLS initial-exec relocation handling with linker options `-shared`, `-soname=so`, `-e`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
- Linker options under test include: `-shared`, `-soname=so`, `-e`.
- Source-level symbols/directives include: `.globl main`, `main`.
- Section or segment structures referenced include: `.section .tdata,"awT",@progbits`, `.text`, `.got`, `.rela.dyn`, `.tdata`.
- Relocation names asserted or exercised include: `R_X86_64_TPOFF64`.
- FileCheck assertion families include: `CHECK`, `DISASM`, `CHECK-NEXT`, `DISASM-EMPTY`, `DISASM-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o` | `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/tls-got.s -o %t2.o` | `ld.lld -shared %t2.o -soname=so -o %t2.so` | `ld.lld -e main %t1.o %t2.so -o %t3` | ...

## Dependencies
- Lit feature gates: `// REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.
- External listed-by-path fixtures referenced in RUN lines include: `%p/Inputs/tls-got.s`.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- TLS relaxations are ABI-sensitive; choosing the wrong model or relocation can link successfully but fail at runtime.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `DISASM`, `CHECK-NEXT`, `DISASM-EMPTY`, `DISASM-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_TPOFF64`.
