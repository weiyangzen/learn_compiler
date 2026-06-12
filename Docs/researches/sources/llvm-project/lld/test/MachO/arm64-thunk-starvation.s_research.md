# Research: sources/llvm-project/lld/test/MachO/arm64-thunk-starvation.s

## Purpose
- Regression coverage for arm64 thunk insertion starvation avoidance with linker options `-arch`, `-lSystem`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`.
- Linker options under test include: `-arch`, `-lSystem`.
- Source-level symbols/directives include: `.globl _f1, _f2, _f3, _f4, _f5, _f6`, `.global _spacer1, _spacer2`, `_spacer1`, `_spacer2`, `.globl _fn1, _fn2, _fn3, _fn4, _fn5, _fn6`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.subsections_via_symbols`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=arm64-apple-darwin %s -o %t.o` | `%lld -arch arm64 -lSystem -o %t.out %t.o`.

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Thunk tests are address-range-sensitive; changes in padding, ordering, or ICF can mask branch reachability regressions.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
