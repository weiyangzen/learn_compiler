# Research: sources/llvm-project/lld/test/ELF/x86-64-retpoline-znow-linkerscript.s

## Purpose
- Regression coverage for retpoline PLT placement under `-z now` with a linker script with linker options `-shared`, `-z`, `-z retpolineplt`, `-z now`, `--script`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `.text`, `.plt`, `.got.plt`, `.dynstr`, `}"`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-shared`, `-z`, `-z retpolineplt`, `-z now`, `--script`.
- Source-level symbols/directives include: `.global _start`, `_start`.
- Section or segment structures referenced include: `.text`, `.plt`, `.got.plt`.
- FileCheck assertion families include: `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o` | `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/shared.s -o %t2.o` | `ld.lld -shared %t2.o -o %t2.so` | `echo "SECTIONS { \` | ...

## Dependencies
- Lit feature gates: `// REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.
- External listed-by-path fixtures referenced in RUN lines include: `%p/Inputs/shared.s`.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Retpoline PLT sequence changes can affect the intended speculation-mitigation contract as well as byte layout.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`.
