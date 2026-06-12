# Research: sources/llvm-project/lld/test/ELF/x86-64-tls-opt-noplt.s

## Purpose
- Regression coverage for TLS optimizations with no-PLT calls with linker options `-shared`, `-soname=t.so`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
- Linker options under test include: `-shared`, `-soname=t.so`.
- Source-level symbols/directives include: `.globl tls0`, `tls0`, `.globl tls1`, `tls1`, `.globl _start`, `_start`.
- Section or segment structures referenced include: `.section .tbss,"awT",@nobits`, `.section .text`, `.rela.dyn`, `.tbss`, `.text`.
- Relocation names asserted or exercised include: `R_X86_64_TPOFF64`.
- FileCheck assertion families include: `RELOC`, `DISASM`, `RELOC-NEXT`, `DISASM-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o` | `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/tls-opt-gdie.s -o %tso.o` | `ld.lld -shared %tso.o -soname=t.so -o %t.so` | `ld.lld %t.o %t.so -o %t1` | ...

## Dependencies
- Lit feature gates: `// REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.
- External listed-by-path fixtures referenced in RUN lines include: `%p/Inputs/tls-opt-gdie.s`.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- TLS relaxations are ABI-sensitive; choosing the wrong model or relocation can link successfully but fail at runtime.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `RELOC`, `DISASM`, `RELOC-NEXT`, `DISASM-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_TPOFF64`.
