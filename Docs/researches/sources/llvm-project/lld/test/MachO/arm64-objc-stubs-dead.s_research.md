# Research: sources/llvm-project/lld/test/MachO/arm64-objc-stubs-dead.s

## Purpose
- Regression coverage for dead stripping of arm64 Objective-C stubs with linker options `-arch`, `-lSystem`, `-U`, `-dead_strip`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-nm`, `FileCheck`.
- Linker options under test include: `-arch`, `-lSystem`, `-U`, `-dead_strip`.
- Source-level symbols/directives include: `.globl _foo`, `_foo`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.section __TEXT,__text`, `.subsections_via_symbols`, `__TEXT,__text`.
- FileCheck assertion families include: `CHECK`, `DEAD`, `DEAD-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=arm64-apple-darwin %s -o %t.o` | `%lld -arch arm64 -lSystem -U _objc_msgSend -o %t.out %t.o` | `llvm-nm %t.out | FileCheck %s` | `%lld -arch arm64 -lSystem -U _objc_msgSend -dead_strip -o %t.out %t.o` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `DEAD`, `DEAD-NOT`.
