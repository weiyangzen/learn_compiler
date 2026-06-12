# Research: sources/llvm-project/lld/test/MachO/application-extension.s

## Purpose
- Regression coverage for application-extension safety diagnostics with linker options `-arch`, `-dylib`, `-bundle`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-otool`, `FileCheck`, `-application_extension`, `2>&1`, `-u`.
- Linker options under test include: `-arch`, `-dylib`, `-bundle`.
- Source-level symbols/directives include: `.globl _foo`, `_foo`, `uuids`, `exports`, `.globl _bar`, `_bar`.
- FileCheck assertion families include: `NOAPPEXT`, `APPEXT`, `WARN`, `NOAPPEXT-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file --no-leading-lines %s %t` | `llvm-mc -filetype=obj -triple=arm64-apple-macos -o %t/foo.o %t/foo.s` | `llvm-mc -filetype=obj -triple=arm64-apple-macos -o %t/bar.o %t/bar.s` | `%lld -arch arm64 -dylib -o %t/foo.dylib %t/foo.o` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Negative assertions depend on preserving both failure mode and diagnostic wording.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `NOAPPEXT`, `APPEXT`, `WARN`, `NOAPPEXT-NOT`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
