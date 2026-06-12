# Research: sources/llvm-project/lld/test/MachO/arm64-thunk-branch-addend.s

## Purpose
- Regression coverage for arm64 thunk targets with branch addends with linker options `-arch`, `-lSystem`, `-interposable`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-arch`, `-lSystem`, `-interposable`.
- Source-level symbols/directives include: `.globl _target`, `_target`, `.globl _spacer`, `_spacer`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.subsections_via_symbols`, `.text`.
- FileCheck assertion families include: `CHECK`, `BASE`, `INTERP`, `CHECK-LABEL`, `CHECK-NEXT`, `BASE-LABEL`, `BASE-NEXT`, `INTERP-LABEL`, `INTERP-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; mkdir %t` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %s -o %t/input.o` | `%lld -arch arm64 -lSystem -o %t/base %t/input.o` | `llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t/base \` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Thunk tests are address-range-sensitive; changes in padding, ordering, or ICF can mask branch reachability regressions.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `BASE`, `INTERP`, `CHECK-LABEL`, `CHECK-NEXT`, `BASE-LABEL`, `BASE-NEXT`, `INTERP-LABEL`, `INTERP-NEXT`.
