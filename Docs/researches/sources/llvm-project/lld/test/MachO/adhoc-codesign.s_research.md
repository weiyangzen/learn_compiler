# Research: sources/llvm-project/lld/test/MachO/adhoc-codesign.s

## Purpose
- Regression coverage for ad hoc code-signature layout and load commands with linker options `-lSystem`, `-arch`, `-execute`, `-dylib`, `-bundle`, `-adhoc_codesign`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `%no-arg-lld`, `%python`.
- Linker options under test include: `-lSystem`, `-arch`, `-execute`, `-dylib`, `-bundle`, `-adhoc_codesign`, `-no_adhoc_codesign`, `-install_name`.
- Source-level symbols/directives include: `.globl _foo`, `_foo`, `.globl _main`, `_main`.
- FileCheck assertion families include: `NO-ADHOC`, `ADHOC`, `CHECK`, `ADHOC-NEXT`, `NO-ADHOC-NOT`, `CS-ID-PRE`, `CS-ID-PRE-NEXT`, `CS-ID-INSTALL`, `CS-ID-NO-INSTALL`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=arm64-apple-macos -o %t/main-arm64-macos.o %t/main.s` | `llvm-mc -filetype=obj -triple=arm64-apple-iossimulator -o %t/main-arm64-sim.o %t/main.s` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/main-x86_64-macos.o %t/main.s` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86, aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.
- External listed-by-path fixtures referenced in RUN lines include: `%p/Inputs/code-signature-check.py`.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `NO-ADHOC`, `ADHOC`, `CHECK`, `ADHOC-NEXT`, `NO-ADHOC-NOT`, `CS-ID-PRE`, `CS-ID-PRE-NEXT`, `CS-ID-INSTALL`, `CS-ID-NO-INSTALL`.
