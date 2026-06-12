# Research: sources/llvm-project/lld/test/MachO/cgprofile-icf.s

## Purpose
- Regression coverage for call-graph profile behavior with ICF with linker options `-e`, `--icf=all`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-nm`, `FileCheck`.
- Linker options under test include: `-e`, `--icf=all`.
- Source-level symbols/directives include: `.globl  D`, `D`, `.globl  C`, `C`, `.globl  B`, `B`, `.globl  A`, `A`.
- Section or segment structures referenced include: `.text`, `.subsections_via_symbols`.
- FileCheck assertion families include: `CHECK`, `NOICF`, `CHECK-NEXT`, `NOICF-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t` | `%lld -e A %t -o %t.out --icf=all` | `llvm-nm --numeric-sort %t.out | FileCheck %s` | `%lld -e A %t -o %t2.out` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `NOICF`, `CHECK-NEXT`, `NOICF-NEXT`.
