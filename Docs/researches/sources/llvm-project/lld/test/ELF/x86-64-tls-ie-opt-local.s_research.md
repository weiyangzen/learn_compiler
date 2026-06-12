# Research: sources/llvm-project/lld/test/ELF/x86-64-tls-ie-opt-local.s

## Purpose
- Regression coverage for optimized local TLS initial-exec relaxation. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
- Source-level symbols/directives include: `tls0`, `tls1`, `.globl _start`, `_start`.
- Section or segment structures referenced include: `.section .tbss,"awT",@nobits`, `.section .text`, `.text`, `.tbss`.
- FileCheck assertion families include: `NORELOC`, `DISASM`, `NORELOC-NEXT`, `DISASM-EMPTY`, `DISASM-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o` | `ld.lld %t.o -o %t1` | `llvm-readobj -r %t1 | FileCheck --check-prefix=NORELOC %s` | `llvm-objdump --no-print-imm-hex -d %t1 | FileCheck --check-prefix=DISASM %s`.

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
- Assertion prefixes to watch: `NORELOC`, `DISASM`, `NORELOC-NEXT`, `DISASM-EMPTY`, `DISASM-NEXT`.
