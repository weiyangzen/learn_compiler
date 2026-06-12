# Research: sources/llvm-project/lld/test/ELF/zstack-size.s

## Purpose
- Regression coverage for `-z stack-size` note emission with linker options `-z`, `-z stack-size=0x1000`, `-z stack-size=0`, `-z stack-size=0x2000`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Linker options under test include: `-z`, `-z stack-size=0x1000`, `-z stack-size=0`, `-z stack-size=0x2000`.
- Source-level symbols/directives include: `.global _start`, `_start`.
- FileCheck assertion families include: `CHECK`, `CHECK1`, `CHECK1-NEXT`, `CHECK2`, `CHECK2-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t` | `ld.lld -z stack-size=0x1000 %t -o %t1` | `llvm-readobj -l %t1 | FileCheck %s -check-prefix=CHECK1` | `ld.lld -z stack-size=0 %t -o %t2` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK1`, `CHECK1-NEXT`, `CHECK2`, `CHECK2-NEXT`.
