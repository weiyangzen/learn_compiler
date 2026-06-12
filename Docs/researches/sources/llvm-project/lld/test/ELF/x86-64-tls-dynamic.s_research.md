# Research: sources/llvm-project/lld/test/ELF/x86-64-tls-dynamic.s

## Purpose
- Regression coverage for dynamic TLS relocation handling with linker options `--hash-style=sysv`, `-shared`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
- Linker options under test include: `--hash-style=sysv`, `-shared`.
- Source-level symbols/directives include: `.global a`, `a`, `b`, `.global c`, `c`.
- Section or segment structures referenced include: `.section .tbss,"awT",@nobits`, `.tbss`, `.got`, `.rela.dyn`, `.text`.
- Relocation names asserted or exercised include: `R_X86_64_DTPMOD64`, `R_X86_64_DTPOFF64`, `R_X86_64_TPOFF64`.
- FileCheck assertion families include: `CHECK`, `DIS`, `CHECK-NEXT`, `DIS-EMPTY`, `DIS-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t` | `ld.lld --hash-style=sysv -shared %t -o %tout` | `llvm-readobj --sections -r %tout | FileCheck %s` | `llvm-objdump --no-print-imm-hex -d %tout | FileCheck %s --check-prefix=DIS`.

## Dependencies
- Lit feature gates: `// REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- TLS relaxations are ABI-sensitive; choosing the wrong model or relocation can link successfully but fail at runtime.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `DIS`, `CHECK-NEXT`, `DIS-EMPTY`, `DIS-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_DTPMOD64`, `R_X86_64_DTPOFF64`, `R_X86_64_TPOFF64`.
