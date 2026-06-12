# Research: sources/llvm-project/lld/test/MachO/allowable-client.s

## Purpose
- Regression coverage for allowable-client load command emission with linker options `-p`, `-dylib`, `-allowable_client`, `-L%t/lib`, `-lallowable_client`, `--check-prefix=NOTALLOWED-IMPLICIT`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `touch`, `%lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-p`, `-dylib`, `-allowable_client`, `-L%t/lib`, `-lallowable_client`, `--check-prefix=NOTALLOWED-IMPLICIT`, `-client_name`, `--check-prefix=NOTALLOWED-EXPLICIT`, `-L%t`.
- Source-level symbols/directives include: `.globl _main`, `_main`.
- Section or segment structures referenced include: `.text`.
- FileCheck assertion families include: `CHECK`, `NOTALLOWED-IMPLICIT`, `NOTALLOWED-EXPLICIT`, `CHECK-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o` | `touch %t/empty.s; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/empty.s -o %t/empty.o` | `mkdir -p %t/lib; %lld -dylib -o %t/lib/liballowable_client.dylib %t/empty.o -allowable_client allowed -allowable_client also_allowed` | ...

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
- Assertion prefixes to watch: `CHECK`, `NOTALLOWED-IMPLICIT`, `NOTALLOWED-EXPLICIT`, `CHECK-NEXT`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
