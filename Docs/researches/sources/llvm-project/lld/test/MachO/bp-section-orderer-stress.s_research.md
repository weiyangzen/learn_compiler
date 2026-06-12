# Research: sources/llvm-project/lld/test/MachO/bp-section-orderer-stress.s

## Purpose
- Regression coverage for basic-block section-ordering stress behavior with linker options `-arch`, `-lSystem`, `-e`, `--icf=all`, `--irpgo-profile=%t.profdata`, `--bp-startup-sort=function`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `%python`, `llvm-mc`, `llvm-profdata`, `%no-fatal-warnings-lld`, `llvm-nm`, `diff`, `%lld`.
- Linker options under test include: `-arch`, `-lSystem`, `-e`, `--icf=all`, `--irpgo-profile=%t.profdata`, `--bp-startup-sort=function`, `--bp-compression-sort-startup-functions`, `--bp-compression-sort=both`, `--numeric-sort`, `--format=just-symbols`.
- Source-level symbols/directives include: `.globl _main`, `_main`.
- Section or segment structures referenced include: `.text`, `.data`, `.subsections_via_symbols`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `%python %s %t.s %t.proftext` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %t.s -o %t.o` | `llvm-profdata merge %t.proftext -o %t.profdata` | `%no-fatal-warnings-lld -arch arm64 -lSystem -e _main --icf=all -o - %t.o --irpgo-profile-sort=%t.profdata --compression-sort-startup-functions --compression-sort=both | llvm-nm --numeric-sort --format=just-symbols - > %t.order1.txt` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
