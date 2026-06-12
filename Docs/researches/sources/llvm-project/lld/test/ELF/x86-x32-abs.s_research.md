# Research: sources/llvm-project/lld/test/ELF/x86-x32-abs.s

## Purpose
- Regression coverage for x32 ABI absolute relocation handling with linker options `-shared`, `--check-prefix=ERR`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Linker options under test include: `-shared`, `--check-prefix=ERR`.
- Source-level symbols/directives include: `.globl hid`, `hid`.
- Section or segment structures referenced include: `.data`, `.rela.dyn`.
- Relocation names asserted or exercised include: `R_X86_64_32`, `R_X86_64_RELATIVE`, `R_X86_64_64`.
- FileCheck assertion families include: `CHECK`, `ERR`, `CHECK-NEXT`, `ERR-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t && split-file %s %t && cd %t` | `llvm-mc -filetype=obj -triple=x86_64-gnux32 a.s -o a.o` | `ld.lld -shared a.o -o a.so` | `llvm-readelf -r a.so | FileCheck %s` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Negative assertions depend on preserving both failure mode and diagnostic wording.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `ERR`, `CHECK-NEXT`, `ERR-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_32`, `R_X86_64_RELATIVE`, `R_X86_64_64`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
