# Research: sources/llvm-project/lld/test/ELF/zdefs.s

## Purpose
- Regression coverage for `-z defs` undefined-symbol enforcement with linker options `-shared`, `-z`, `-z defs`, `-check-prefix=ERR`, `-z undefs`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `FileCheck`, `count`.
- Linker options under test include: `-shared`, `-z`, `-z defs`, `-check-prefix=ERR`, `-z undefs`.
- Section or segment structures referenced include: `.text`.
- FileCheck assertion families include: `CHECK`, `ERR`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o` | `ld.lld -shared %t.o -o %t1.so` | `not ld.lld -z defs -shared %t.o -o /dev/null 2>&1 | FileCheck -check-prefix=ERR %s` | `ld.lld -z defs -z undefs -shared %t.o -o /dev/null 2>&1 | count 0`.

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
- Assertion prefixes to watch: `CHECK`, `ERR`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
