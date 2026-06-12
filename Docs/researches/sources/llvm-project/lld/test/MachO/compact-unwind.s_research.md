# Research: sources/llvm-project/lld/test/MachO/compact-unwind.s

## Purpose
- Regression coverage for compact unwind emission with linker options `-arch`, `-lSystem`, `-lc++`, `-dead_strip`, `-rename_section`, `-dylib`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `%lld-watchos`, `\`.
- Linker options under test include: `-arch`, `-lSystem`, `-lc++`, `-dead_strip`, `-rename_section`, `-dylib`.
- Source-level symbols/directives include: `.globl _my_personality, _exception0`, `_foo`, `_bar`, `_my_personality`, `_exception0`, `.globl _main, _quux, _my_personality, _exception1`, `_main`, `_quux`, `.globl _abs`, `_baz`.
- Section or segment structures referenced include: `.text`, `.data`, `.section __TEXT,__gcc_except_tab`, `.subsections_via_symbols`, `__DATA_CONST,__got`, `__TEXT,__text`, `__TEXT,__gcc_except_tab`.
- FileCheck assertion families include: `FIRST`, `CHECK`, `SECOND`, `NOUNWIND`, `FIRST-NEXT`, `FIRST-DAG`, `SECOND-NEXT`, `SECOND-DAG`, `CHECK-DAG`, `CHECK-NEXT`, `CHECK-NOT`, `NOUNWIND-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin19.0.0 -emit-compact-unwind-non-canonical=true %t/my-personality.s -o %t/x86_64-my-personality.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin19.0.0 -emit-compact-unwind-non-canonical=true %t/main.s -o %t/x86_64-main.o` | `%lld -arch x86_64 -lSystem -lc++ %t/x86_64-my-personality.o %t/x86_64-main.o -o %t/x86_64-personality-first` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86, aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Compact-unwind encodings must stay compatible with Apple unwinder expectations and personality/LSDA relocation rules.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `FIRST`, `CHECK`, `SECOND`, `NOUNWIND`, `FIRST-NEXT`, `FIRST-DAG`, `SECOND-NEXT`, `SECOND-DAG`, `CHECK-DAG`, `CHECK-NEXT`.
