# Research: sources/llvm-project/lld/test/MachO/arm64-32-dtrace.s

## Purpose
- Regression coverage for arm64_32 DTrace relocation handling with linker options `-arch`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld-watchos`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-arch`.
- Source-level symbols/directives include: `_main`.
- Section or segment structures referenced include: `.subsections_via_symbols`.
- FileCheck assertion families include: `CHECK`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=arm64_32-apple-watchos %t/arm64-32-dtrace.s -o %t/arm64-32-dtrace.o` | `%lld-watchos -arch arm64_32 -o %t/arm64-32-dtrace %t/arm64-32-dtrace.o` | `llvm-objdump --macho -D %t/arm64-32-dtrace | FileCheck %s --check-prefix=CHECK`.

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
- Assertion prefixes to watch: `CHECK`.
