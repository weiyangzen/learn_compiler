# Research: sources/llvm-project/lld/test/MachO/bundle-loader.s

## Purpose
- Regression coverage for bundle-loader symbol resolution with linker options `-lSystem`, `-dylib`, `-install_name`, `-bundle`, `-bundle_loader`, `--check-prefix`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-nm`, `FileCheck`, `llvm-objdump`.
- Linker options under test include: `-lSystem`, `-dylib`, `-install_name`, `-bundle`, `-bundle_loader`, `--check-prefix`.
- Source-level symbols/directives include: `.globl my_func`, `my_func`, `my_user`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.text`, `__TEXT,__text`.
- FileCheck assertion families include: `CHECK`, `BUNDLE`, `BUNDLE-OBJ`, `BUNDLE2`, `ERROR`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/2.s -o %t/2.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/3.s -o %t/3.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/main.s -o %t/main.o` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Negative assertions depend on preserving both failure mode and diagnostic wording.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `BUNDLE`, `BUNDLE-OBJ`, `BUNDLE2`, `ERROR`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
