# Research: sources/llvm-project/lld/test/MachO/arm64-32-reloc-got-load.s

## Purpose
- Regression coverage for arm64_32 GOT-load relocations with linker options `-lSystem`, `-arch`, `-dylib`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld-watchos`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-lSystem`, `-arch`, `-dylib`.
- Source-level symbols/directives include: `.globl _main, _foo, _bar`, `_main`, `.globl _foo, _bar`, `_foo`, `_bar`.
- Section or segment structures referenced include: `__TEXT,__text`.
- Relocation names asserted or exercised include: `R_OFF`.
- FileCheck assertion families include: `STATIC`, `DYLIB`, `STATIC-LABEL`, `STATIC-NEXT`, `STATIC-DAG`, `DYLIB-LABEL`, `DYLIB-NEXT`, `DYLIB-EMPTY`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=arm64_32-apple-darwin %t/main.s -o %t/main.o` | `llvm-mc -filetype=obj -triple=arm64_32-apple-darwin %t/foobar.s -o %t/foobar.o` | `%lld-watchos -lSystem -arch arm64_32 -o %t/static %t/main.o %t/foobar.o` | ...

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
- Assertion prefixes to watch: `STATIC`, `DYLIB`, `STATIC-LABEL`, `STATIC-NEXT`, `STATIC-DAG`, `DYLIB-LABEL`, `DYLIB-NEXT`, `DYLIB-EMPTY`.
- Relocation-sensitive signal includes: `R_OFF`.
