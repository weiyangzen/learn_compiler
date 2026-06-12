# Research: sources/llvm-project/lld/test/MachO/bp-section-orderer.s

## Purpose
- Regression coverage for basic-block section ordering with linker options `-arch`, `-lSystem`, `-e`, `--irpgo-profile`, `--bp-startup-sort=function`, `--verbose-bp-section-orderer`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `llvm-profdata`, `%no-fatal-warnings-lld`, `FileCheck`, `%lld`, `llvm-nm`.
- Linker options under test include: `-arch`, `-lSystem`, `-e`, `--irpgo-profile`, `--bp-startup-sort=function`, `--verbose-bp-section-orderer`, `--check-prefix=STARTUP`, `--irpgo-profile=%t/a.profdata`, `--icf=all`, `--bp-compression-sort=none`, `--check-prefix=STARTUP-ICF`, `-order_file`, `--compression-sort=both`, `--numeric-sort`.
- Source-level symbols/directives include: `.globl _main, A, _B, l_C.__uniq.111111111111111111111111111111111111111.llvm.2222222222222222222`, `_main`, `A`, `_B`, `l_C.__uniq.111111111111111111111111111111111111111.llvm.2222222222222222222`, `D`, `E`, `F`, `merged1.Tgm`, `merged2.Tgm`.
- Section or segment structures referenced include: `.text`, `.data`, `.bss`, `.subsections_via_symbols`.
- FileCheck assertion families include: `STARTUP`, `STARTUP-ICF`, `ORDERFILE`, `COMPRESSION-FUNC`, `COMPRESSION-DATA`, `COMPRESSION-BOTH`, `COMPRESSION-ICF-FUNC`, `ORDERFILE-DAG`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t && split-file %s %t` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/a.s -o %t/a.o` | `llvm-profdata merge %t/a.proftext -o %t/a.profdata` | `%no-fatal-warnings-lld -arch arm64 -lSystem -e _main -o %t/a.out %t/a.o --irpgo-profile-sort=%t/a.profdata --verbose-bp-section-orderer 2>&1 | FileCheck %s --check-prefix=STARTUP` | ...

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
- Assertion prefixes to watch: `STARTUP`, `STARTUP-ICF`, `ORDERFILE`, `COMPRESSION-FUNC`, `COMPRESSION-DATA`, `COMPRESSION-BOTH`, `COMPRESSION-ICF-FUNC`, `ORDERFILE-DAG`.
