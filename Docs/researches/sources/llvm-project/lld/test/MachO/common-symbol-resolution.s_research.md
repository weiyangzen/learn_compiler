# Research: sources/llvm-project/lld/test/MachO/common-symbol-resolution.s

## Purpose
- Regression coverage for common symbol resolution with linker options `-lSystem`, `-order_file`, `-dylib`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-ar`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-lSystem`, `-order_file`, `-dylib`.
- Source-level symbols/directives include: `.comm _foo, 1`, `.globl _bar`, `_bar`, `.weak_definition _foo`, `.comm _foo, 2`, `.globl _foo`, `_foo`, `.comm _foo_end, 1`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `__DATA,__common`, `__TEXT,__text`.
- FileCheck assertion families include: `LARGER-COMMON`, `DEFINED`, `WEAK-DEFINED`, `COMMON`, `LARGER-COMMON-DAG`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/common.s -o %t/common.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-common.s -o %t/weak-common.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/defined.s -o %t/defined.o` | ...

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
- Assertion prefixes to watch: `LARGER-COMMON`, `DEFINED`, `WEAK-DEFINED`, `COMMON`, `LARGER-COMMON-DAG`.
