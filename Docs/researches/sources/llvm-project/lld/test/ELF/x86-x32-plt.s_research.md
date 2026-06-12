# Research: sources/llvm-project/lld/test/ELF/x86-x32-plt.s

## Purpose
- Regression coverage for x32 ABI PLT/GOT relocation handling with linker options `-shared`, `-soname=t2`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `llvm-objdump`.
- Linker options under test include: `-shared`, `-soname=t2`.
- Source-level symbols/directives include: `.global _start`, `_start`, `local`.
- Section or segment structures referenced include: `.plt`, `.got.plt`.
- Relocation names asserted or exercised include: `R_X86_64_JUMP_SLOT`.
- FileCheck assertion families include: `CHECK`, `DISASM`, `CHECK-NEXT`, `DISASM-NEXT`, `DISASM-EMPTY`, `DISASM-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-gnux32 %s -o %t.o` | `llvm-mc -filetype=obj -triple=x86_64-gnux32 %p/Inputs/shared.s -o %t2.o` | `ld.lld -shared -soname=t2 %t2.o -o %t2.so` | `ld.lld %t.o %t2.so -o %t` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.
- External listed-by-path fixtures referenced in RUN lines include: `%p/Inputs/shared.s`.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `DISASM`, `CHECK-NEXT`, `DISASM-NEXT`, `DISASM-EMPTY`, `DISASM-NOT`.
- Relocation-sensitive signal includes: `R_X86_64_JUMP_SLOT`.
