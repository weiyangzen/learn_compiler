# Research: sources/llvm-project/lld/test/ELF/x86-64-zrel-zrela.s

## Purpose
- Regression coverage for `-z rel`/`-z rela` relocation-section selection with linker options `-shared`, `-z`, `-z rela`, `-z rel`, `--fatal-warnings`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Linker options under test include: `-shared`, `-z`, `-z rela`, `-z rel`, `--fatal-warnings`.
- Source-level symbols/directives include: `.globl _start`, `_start`.
- Section or segment structures referenced include: `.data`, `.rela.dyn`, `.plt`, `.rel.dyn`.
- Relocation names asserted or exercised include: `R_X86_64_RELATIVE`, `R_X86_64_GLOB_DAT`, `R_X86_64_64`, `R_X86_64_JUMP_SLOT`.
- FileCheck assertion families include: `RELA`, `REL`, `RELA-NEXT`, `REL-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o` | `ld.lld -shared %t.o -o %t.so` | `llvm-readobj -d -r %t.so | FileCheck --check-prefix=RELA %s` | `ld.lld -shared -z rela %t.o -o %t1.so` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `RELA`, `REL`, `RELA-NEXT`, `REL-NEXT`.
- Relocation-sensitive signal includes: `R_X86_64_RELATIVE`, `R_X86_64_GLOB_DAT`, `R_X86_64_64`, `R_X86_64_JUMP_SLOT`.
