# Research: sources/llvm-project/lld/test/MachO/archive.s

## Purpose
- Regression coverage for single-architecture selection with linker options `-noall_load`, `-all_load`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `llvm-ar`, `%lld`, `llvm-nm`, `FileCheck`, `cp`.
- Linker options under test include: `-noall_load`, `-all_load`.
- Source-level symbols/directives include: `.globl _boo`, `_boo`, `.globl _bar`, `_bar`, `.globl _undefined, _unused`, `_unused`, `.globl _main`, `_main`.
- FileCheck assertion families include: `CHECK`, `ARCHIVE-FIRST`, `VISIBLE-NOT`, `ALL-LOAD`, `NO-ALL-LOAD-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/2.s -o %t/2.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/3.s -o %t/3.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/4.s -o %t/4.o` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `ARCHIVE-FIRST`, `VISIBLE-NOT`, `ALL-LOAD`, `NO-ALL-LOAD-NOT`.
