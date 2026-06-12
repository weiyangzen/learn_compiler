# Research: sources/llvm-project/lld/test/MachO/alias-option.s

## Purpose
- Regression coverage for `-alias` option parsing and symbol rewriting with linker options `-alias`, `-u`, `-exported_symbol`, `--check-prefix=MISSING`, `-dead_strip`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-nm`, `FileCheck`.
- Linker options under test include: `-alias`, `-u`, `-exported_symbol`, `--check-prefix=MISSING`, `-dead_strip`.
- Source-level symbols/directives include: `.globl _foo`, `_foo`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.subsections_via_symbols`.
- FileCheck assertion families include: `BAR`, `MISSING`, `MAIN`, `MULTIPLE`, `MISSING-DAG`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/foo.o %t/foo.s` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/main.o %t/main.s` | `%lld -alias _foo _bar -u _bar -exported_symbol _bar %t/main.o %t/foo.o -o %t/bar.o` | ...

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
- Assertion prefixes to watch: `BAR`, `MISSING`, `MAIN`, `MULTIPLE`, `MISSING-DAG`.
- The test includes expected-failure coverage through `not`, so a successful command can indicate a regression.
