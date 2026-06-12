# Research: sources/llvm-project/lld/test/ELF/x86-64-tlsdesc-gd.s

## Purpose
- Regression coverage for TLSDESC global-dynamic relocation and relaxation with linker options `-shared`, `-soname=t1.so`, `-z`, `-z rel`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `.globl`, `c:`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`, `llvm-readelf`.
- Linker options under test include: `-shared`, `-soname=t1.so`, `-z`, `-z rel`.
- Source-level symbols/directives include: `.globl a`, `a`, `b`.
- Section or segment structures referenced include: `.section .tbss`, `.tbss`, `.got`, `.rela.dyn`, `.rel.dyn`.
- Relocation names asserted or exercised include: `R_X86_64_TLSDESC`, `R_X86_64_TPOFF64`.
- FileCheck assertion families include: `GD-RELA`, `GD`, `GD-REL`, `NOREL`, `LE`, `IE-REL`, `IE`, `GD-RELA-NEXT`, `GD-REL-NEXT`, `GD-NEXT`, `LE-NEXT`, `IE-REL-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o` | `echo '.tbss; .globl c; c: .zero 4' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o` | `ld.lld -shared -soname=t1.so %t1.o -o %t1.so` | `ld.lld -shared %t.o %t1.o -o %t.so` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- TLS relaxations are ABI-sensitive; choosing the wrong model or relocation can link successfully but fail at runtime.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `GD-RELA`, `GD`, `GD-REL`, `NOREL`, `LE`, `IE-REL`, `IE`, `GD-RELA-NEXT`, `GD-REL-NEXT`, `GD-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_TLSDESC`, `R_X86_64_TPOFF64`.
