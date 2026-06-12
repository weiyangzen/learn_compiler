# Research: sources/llvm-project/lld/test/MachO/cgprofile-obj.s

## Purpose
- Regression coverage for call-graph profile object parsing with linker options `-lSystem`, `-e`, `--no-call-graph-profile-sort`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-nm`, `FileCheck`.
- Linker options under test include: `-lSystem`, `-e`, `--no-call-graph-profile-sort`.
- Source-level symbols/directives include: `D`, `.globl C`, `C`, `.globl B`, `B`, `.globl A`, `A`, `Aa`.
- Section or segment structures referenced include: `.text`, `.subsections_via_symbols`.
- FileCheck assertion families include: `CHECK`, `NO-CG`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` | `%lld -lSystem -e A -o %t.out %t.o` | `llvm-nm --numeric-sort %t.out | FileCheck %s` | `%lld --no-call-graph-profile-sort -lSystem -e A -o %t.out %t.o` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `NO-CG`.
