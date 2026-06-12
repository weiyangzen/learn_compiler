# Research: sources/llvm-project/lld/test/MachO/arm64-branch-addend-stubs.s

## Purpose
- Regression coverage for arm64 branch-addend stubs with linker options `-arch`, `-dylib`, `-lSystem`, `-flat_namespace`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-arch`, `-dylib`, `-lSystem`, `-flat_namespace`.
- Source-level symbols/directives include: `.globl _target_func, _caller`, `_target_func`, `_caller`.
- Section or segment structures referenced include: `.text`, `.subsections_via_symbols`.
- FileCheck assertion families include: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; mkdir -p %t` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %s -o %t/test.o` | `%lld -arch arm64 -dylib -lSystem -flat_namespace %t/test.o -o %t/test.dylib` | `llvm-objdump --no-print-imm-hex --macho -d %t/test.dylib | FileCheck %s`.

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`.
