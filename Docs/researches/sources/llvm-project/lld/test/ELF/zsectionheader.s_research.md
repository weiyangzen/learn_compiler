# Research: sources/llvm-project/lld/test/ELF/zsectionheader.s

## Purpose
- Regression coverage for `-z sectionheader` and omitted section-header behavior with linker options `-shared`, `-z`, `-z nosectionheader`, `-z sectionheader`, `-r`, `--check-prefix=ERR`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `count`, `llvm-readelf`, `FileCheck`, `llvm-strings`.
- Linker options under test include: `-shared`, `-z`, `-z nosectionheader`, `-z sectionheader`, `-r`, `--check-prefix=ERR`.
- Source-level symbols/directives include: `.globl _start`, `_start`.
- Section or segment structures referenced include: `.section nonalloc,""`.
- FileCheck assertion families include: `CHECK`, `SHDR`, `NOSHDR`, `NOSHDR-STR`, `ERR`, `CHECK-NEXT`, `SHDR-NEXT`, `NOSHDR-NEXT`, `NOSHDR-STR-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o` | `ld.lld -shared -z nosectionheader -z sectionheader %t.o -o %t.so 2>&1 | count 0` | `llvm-readelf -hS %t.so | FileCheck %s --check-prefixes=CHECK,SHDR` | `ld.lld -shared -z nosectionheader %t.o -o %t0.so` | ...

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
- Assertion prefixes to watch: `CHECK`, `SHDR`, `NOSHDR`, `NOSHDR-STR`, `ERR`, `CHECK-NEXT`, `SHDR-NEXT`, `NOSHDR-NEXT`, `NOSHDR-STR-NOT`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
