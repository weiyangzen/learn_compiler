# Research: sources/llvm-project/lld/test/MachO/arm64-stubs.s

## Purpose
- Regression coverage for arm64 symbol stub generation with linker options `-arch`, `-dylib`, `-install_name`, `-lSystem`, `-no_fixup_chains`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `%lld-watchos`.
- Linker options under test include: `-arch`, `-dylib`, `-install_name`, `-lSystem`, `-no_fixup_chains`.
- Source-level symbols/directives include: `.globl _foo`, `_foo`, `.globl _bar`, `_bar`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.text`, `__TEXT,__stubs`, `__TEXT,__stub_helper`.
- Relocation names asserted or exercised include: `R_HEADER`, `R_BIND_OFF_ADDR`.
- FileCheck assertion families include: `CHECK`, `CHECK-NEXT`, `CHECK-LABEL`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/foo.s -o %t/foo.o` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/bar.s -o %t/bar.o` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/test.s -o %t/test.o` | ...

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
- Assertion prefixes to watch: `CHECK`, `CHECK-NEXT`, `CHECK-LABEL`.
- Relocation-sensitive signal includes: `R_HEADER`, `R_BIND_OFF_ADDR`.
