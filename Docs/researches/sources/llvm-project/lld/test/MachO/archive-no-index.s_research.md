# Research: sources/llvm-project/lld/test/MachO/archive-no-index.s

## Purpose
- Regression coverage for single-architecture selection with linker options `-all_load`, `-force_load`, `-ObjC`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `llvm-ar`, `%lld`, `llvm-nm`, `FileCheck`.
- Linker options under test include: `-all_load`, `-force_load`, `-ObjC`.
- Source-level symbols/directives include: `.global _foo`, `_foo`, `.global _bar`, `_bar`, `.global _main`, `_main`.
- Section or segment structures referenced include: `.section __DATA,__objc_catlist`, `.section __TEXT,__text`, `__DATA,__objc_catlist`, `__TEXT,__text`.
- FileCheck assertion families include: `CHECK`, `CHECK-NOT`, `FORCED-LOAD`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/main.o %t/main.s` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/lib.o %t/lib.s` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/lib2.o %t/lib2.s` | ...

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
- Assertion prefixes to watch: `CHECK`, `CHECK-NOT`, `FORCED-LOAD`.
