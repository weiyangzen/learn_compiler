# Research: sources/llvm-project/lld/test/MachO/archive-symbol-resolution.s

## Purpose
- Regression coverage for single-architecture selection with linker options `-dylib`, `-lSystem`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-ar`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-dylib`, `-lSystem`.
- Source-level symbols/directives include: `.global f, g`, `g`, `.global f`, `f`, `.global g`, `.global _main`, `_main`.
- Section or segment structures referenced include: `.section __TEXT,test_g`, `.section __TEXT,test_f1`, `.section __TEXT,test_f2`, `.section __TEXT,test_fg`.
- FileCheck assertion families include: `CHECK`, `DYLIB-FIRST`, `DYLIB-FIRST-DAG`, `DYLIB-FIRST-NEXT`, `ARCHIVE-FIRST`, `ARCHIVE-FIRST-DAG`, `ARCHIVE-FIRST-NEXT`, `ARCHIVE-FIRST-EMPTY`, `ARCHIVE-PRIORITY`, `ARCHIVE-PRIORITY-DAG`, `ARCHIVE-PRIORITY-NEXT`, `ARCHIVE-PRIORITY-EMPTY`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/g.s  -o %t/g.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/f1.s -o %t/f1.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/f2.s -o %t/f2.o` | ...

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
- Assertion prefixes to watch: `CHECK`, `DYLIB-FIRST`, `DYLIB-FIRST-DAG`, `DYLIB-FIRST-NEXT`, `ARCHIVE-FIRST`, `ARCHIVE-FIRST-DAG`, `ARCHIVE-FIRST-NEXT`, `ARCHIVE-FIRST-EMPTY`, `ARCHIVE-PRIORITY`, `ARCHIVE-PRIORITY-DAG`.
