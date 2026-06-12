# Research: sources/llvm-project/lld/test/MachO/abs-duplicate.s

## Purpose
- Regression coverage for duplicate absolute symbol diagnostics with linker options `-lSystem`, `-dead_strip`, `--dead-strip-duplicates`, `-map`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `FileCheck`, `llvm-objdump`.
- Linker options under test include: `-lSystem`, `-dead_strip`, `--dead-strip-duplicates`, `-map`.
- Source-level symbols/directives include: `.globl _weakfoo`, `.weak_definition _weakfoo`, `.globl _main, _weakfoo`, `_main`.
- Section or segment structures referenced include: `.text`, `__TEXT,__text`.
- FileCheck assertion families include: `CHECK`, `DUP`, `DUPMAP`, `CHECK-NEXT`, `DUP-LABEL`, `DUP-NEXT`, `DUPMAP-LABEL`, `DUPMAP-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weakfoo.s -o %t/weakfoo.o` | `not %lld -lSystem %t/test.o %t/weakfoo.o -o /dev/null 2>&1 | FileCheck %s` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Negative assertions depend on preserving both failure mode and diagnostic wording.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `DUP`, `DUPMAP`, `CHECK-NEXT`, `DUP-LABEL`, `DUP-NEXT`, `DUPMAP-LABEL`, `DUPMAP-NOT`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
