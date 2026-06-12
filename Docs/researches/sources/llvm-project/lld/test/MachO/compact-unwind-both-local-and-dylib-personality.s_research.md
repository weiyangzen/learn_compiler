# Research: sources/llvm-project/lld/test/MachO/compact-unwind-both-local-and-dylib-personality.s

## Purpose
- Regression coverage for compact unwind with local and dylib personalities with linker options `-lSystem`, `-lc++`, `-dylib`, `--check-prefix=ERRORCHECK`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `yaml2obj`, `llvm-nm`, `grep`, `FileCheck`, `%lld`, `llvm-objdump`.
- Linker options under test include: `-lSystem`, `-lc++`, `-dylib`, `--check-prefix=ERRORCHECK`.
- Source-level symbols/directives include: `.globl _main, _personality_1, _personality_2, _personality_3, _personality_4`, `_baz1`, `_baz2`, `_baz3`, `_baz4`, `_main`, `_personality_1`, `_personality_2`, `_personality_3`, `_personality_4`.
- Section or segment structures referenced include: `.text`, `.subsections_via_symbols`, `__DATA_CONST,__got`.
- FileCheck assertion families include: `PRECHECK`, `POSTCHECK`, `A`, `CHECK`, `BC`, `C`, `D`, `ERRORCHECK`, `PRECHECK-NOT`, `A-NEXT`, `BC-NEXT`, `BC-EMPTY`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -emit-compact-unwind-non-canonical=true -filetype=obj  -triple=x86_64-apple-darwin19.0.0 %t/user_2.s -o %t/user_2.o` | `llvm-mc -emit-compact-unwind-non-canonical=true -filetype=obj -triple=x86_64-apple-darwin19.0.0 %t/user_3.s -o %t/user_3.o` | `llvm-mc -emit-compact-unwind-non-canonical=false -filetype=obj -triple=x86_64-apple-darwin19.0.0 %t/user_4.s -o %t/user_4.o` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Negative assertions depend on preserving both failure mode and diagnostic wording.
- Compact-unwind encodings must stay compatible with Apple unwinder expectations and personality/LSDA relocation rules.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `PRECHECK`, `POSTCHECK`, `A`, `CHECK`, `BC`, `C`, `D`, `ERRORCHECK`, `PRECHECK-NOT`, `A-NEXT`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
