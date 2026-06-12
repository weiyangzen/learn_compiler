# Research: sources/llvm-project/lld/test/ELF/x86-64-split-stack-prologue-adjust-silent.s

## Purpose
- Regression coverage for split-stack prologue adjustment no-op/silent cases with linker options `--defsym`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `--defsym`.
- Source-level symbols/directives include: `unknown_prologue`.
- Section or segment structures referenced include: `.text`, `.section .note.GNU-split-stack,"",@progbits`, `.section .note.GNU-no-split-stack,"",@progbits`, `.note.GNU-no-split-stack`, `.note.GNU-split-stack`.
- FileCheck assertion families include: `CHECK`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o` | `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/x86-64-split-stack-main.s -o %t2.o` | `ld.lld --defsym __morestack=0x100 --defsym __morestack_non_split=0x200 %t1.o %t2.o -o %t` | `llvm-objdump -d %t 2>&1 | FileCheck %s`.

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.
- External listed-by-path fixtures referenced in RUN lines include: `%p/Inputs/x86-64-split-stack-main.s`.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`.
