# Research: sources/llvm-project/lld/test/MachO/arm64-objc-stubs-fix.s

## Purpose
- Regression coverage for arm64 Objective-C stub fixups with linker options `-arch`, `-lSystem`, `-fixup_chains`, `-e`, `-U`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-otool`, `FileCheck`.
- Linker options under test include: `-arch`, `-lSystem`, `-fixup_chains`, `-e`, `-U`.
- Source-level symbols/directives include: `.globl _objc_msgSend`, `_objc_msgSend`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.text`, `__TEXT,__objc_stubs`.
- FileCheck assertion families include: `CHECK`, `FIRST`, `SECOND`, `CHECK-NEXT`, `FIRST-NEXT`, `SECOND-NEXT`, `CHECK-EMPTY`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=arm64-apple-darwin %s -o %t.o` | `%lld -arch arm64 -lSystem  -fixup_chains -o %t.out %t.o` | `llvm-otool -vs __TEXT __objc_stubs %t.out | FileCheck %s --check-prefix=CHECK --check-prefix=FIRST` | `%lld -arch arm64 -lSystem  -fixup_chains -e _dummy -U _dummy -o %t.out %t.o` | ...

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
- Assertion prefixes to watch: `CHECK`, `FIRST`, `SECOND`, `CHECK-NEXT`, `FIRST-NEXT`, `SECOND-NEXT`, `CHECK-EMPTY`.
