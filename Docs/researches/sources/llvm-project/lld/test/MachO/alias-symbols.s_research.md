# Research: sources/llvm-project/lld/test/MachO/alias-symbols.s

## Purpose
- Regression coverage for Mach-O symbol aliases with linker options `-lSystem`, `-dead_strip`, `-alias`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `-alias`.
- Linker options under test include: `-lSystem`, `-dead_strip`, `-alias`.
- Source-level symbols/directives include: `.globl _extern_alias_to_strong, _weak_extern_alias_to_weak`, `.weak_definition _weak_extern_alias_to_weak`, `.private_extern _pext_alias`, `.globl _weak_extern_alias_to_strong`, `.weak_definition _weak_extern_alias_to_strong`, `.globl _no_dead_strip_alias`, `.globl _alias_to_pext`, `.globl _weak_extern_alias_to_weak`, `.globl _strong, _weak_1, _weak_2, _dead`, `.private_extern _pext`.
- Section or segment structures referenced include: `.subsections_via_symbols`, `__TEXT,__text`.
- FileCheck assertion families include: `CHECK`, `STRIPPED`, `CHECK-DAG`, `STRIPPED-NEXT`, `STRIPPED-EMPTY`, `DUP`, `DUP-NEXT`, `WEAK-1-DAG`, `WEAK-2-DAG`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/aliases.s -o %t/aliases.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/definitions.s -o %t/definitions.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-extern-alias-to-weak.s -o %t/weak-extern-alias-to-weak.o` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Negative assertions depend on preserving both failure mode and diagnostic wording.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `STRIPPED`, `CHECK-DAG`, `STRIPPED-NEXT`, `STRIPPED-EMPTY`, `DUP`, `DUP-NEXT`, `WEAK-1-DAG`, `WEAK-2-DAG`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
