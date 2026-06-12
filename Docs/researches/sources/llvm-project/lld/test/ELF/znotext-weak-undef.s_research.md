# Research: sources/llvm-project/lld/test/ELF/znotext-weak-undef.s

## Purpose
- Regression coverage for `-z notext` with weak undefined symbols with linker options `-z`, `-z notext`, `-shared`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-readobj`.
- Linker options under test include: `-z`, `-z notext`, `-shared`.
- Source-level symbols/directives include: `_start`.
- Relocation names asserted or exercised include: `R_X86_64_32`.
- FileCheck assertion families include: `CHECK`, `EXE`, `EXE-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o` | `not ld.lld -z notext -shared %t.o -o /dev/null 2>&1 | FileCheck %s` | `ld.lld -z notext %t.o -o %t` | `llvm-readobj -r %t | FileCheck %s --check-prefix=EXE`.

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Negative assertions depend on preserving both failure mode and diagnostic wording.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `EXE`, `EXE-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_32`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
