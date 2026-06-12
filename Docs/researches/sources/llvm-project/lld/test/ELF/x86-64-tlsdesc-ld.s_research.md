# Research: sources/llvm-project/lld/test/ELF/x86-64-tlsdesc-ld.s

## Purpose
- Regression coverage for TLSDESC local-dynamic relocation and relaxation with linker options `-shared`, `-r`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`, `llvm-readelf`.
- Linker options under test include: `-shared`, `-r`.
- Source-level symbols/directives include: `a`, `b`.
- Section or segment structures referenced include: `.section .tbss`, `.rela.dyn`, `.tbss`.
- Relocation names asserted or exercised include: `R_X86_64_TLSDESC`.
- FileCheck assertion families include: `LD-REL`, `LD`, `NOREL`, `LE`, `RELOCATABLE`, `LD-REL-NEXT`, `LD-NEXT`, `LE-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o` | `ld.lld -shared %t.o -o %t.so` | `llvm-readobj -r %t.so | FileCheck --check-prefix=LD-REL %s` | `llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t.so | FileCheck --check-prefix=LD %s` | ...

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
- Assertion prefixes to watch: `LD-REL`, `LD`, `NOREL`, `LE`, `RELOCATABLE`, `LD-REL-NEXT`, `LD-NEXT`, `LE-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_TLSDESC`.
