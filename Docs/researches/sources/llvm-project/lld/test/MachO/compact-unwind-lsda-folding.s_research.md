# Research: sources/llvm-project/lld/test/MachO/compact-unwind-lsda-folding.s

## Purpose
- Regression coverage for compact unwind LSDA folding with linker options `-dylib`, `--icf=all`, `-lSystem`, `-lc++`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-dylib`, `--icf=all`, `-lSystem`, `-lc++`.
- Source-level symbols/directives include: `Lfunc_begin0`, `Ltmp0`, `Ltmp1`, `Ltmp2`, `Lfunc_end0`, `GCC_except_table1`, `Lexception0`, `Lttbaseref0`, `Lcst_begin0`, `Lcst_end0`.
- Section or segment structures referenced include: `.section	__TEXT,__text,regular,pure_instructions`, `.section	__TEXT,__gcc_except_tab`, `.subsections_via_symbols`, `__TEXT,__text`, `__TEXT,__gcc_except_tab`.
- FileCheck assertion families include: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; mkdir %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos11.0 -emit-compact-unwind-non-canonical=true -o %t/lsda.o %s` | `%lld -dylib --icf=all -lSystem -lc++ -o %t/liblsda.dylib %t/lsda.o` | `llvm-objdump --macho --syms --unwind-info %t/liblsda.dylib | FileCheck %s`.

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Compact-unwind encodings must stay compatible with Apple unwinder expectations and personality/LSDA relocation rules.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`.
