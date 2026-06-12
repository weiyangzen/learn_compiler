# Research: sources/llvm-project/lld/test/ELF/x86-64-split-stack-prologue-adjust-success.s

## Purpose
- Regression coverage for successful split-stack prologue adjustment with linker options `--defsym`, `-z`, `-z notext`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `--defsym`, `-z`, `-z notext`.
- Source-level symbols/directives include: `foo`.
- Section or segment structures referenced include: `.section .text,"ax",@progbits,unique,0`, `.section .text,"ax",@progbits,unique,1`, `.section	.note.GNU-stack,"",@progbits`, `.section	.note.GNU-split-stack,"",@progbits`, `.text`, `.note.GNU-stack`, `.note.GNU-split-stack`.
- FileCheck assertion families include: `CHECK`, `CHECK-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o` | `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/x86-64-split-stack-extra.s -o %t2.o` | `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/x86-64-split-stack-main.s -o %t3.o` | `ld.lld --defsym __morestack=0x100 --defsym __morestack_non_split=0x200 %t1.o %t2.o %t3.o -o %t -z notext` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.
- External listed-by-path fixtures referenced in RUN lines include: `%p/Inputs/x86-64-split-stack-extra.s`, `%p/Inputs/x86-64-split-stack-main.s`.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK-NEXT`.
