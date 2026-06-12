# Research: sources/llvm-project/lld/test/MachO/U-dynamic-lookup.s

## Purpose
- Regression coverage for `-U dynamic_lookup` handling with linker options `-dylib`, `-lSystem`, `-U`, `-u`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- Linker options under test include: `-dylib`, `-lSystem`, `-U`, `-u`.
- Source-level symbols/directives include: `.globl _foo`, `_foo`, `.weak_definition _foo`, `.globl _main`, `_main`.
- FileCheck assertion families include: `DYNAMIC`, `DYNAMICSYM`, `NOTDYNAMIC`, `TWOLEVEL`, `TWOLEVELSYM`, `WEAKDEF`, `WEAKDEFSYM`, `TWOLEVELWEAK`, `TWOLEVELWEAKSYM`, `DYNAMIC-NOT`, `DYNAMICSYM-NOT`, `DYNAMICSYM-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/foo.o %t/foo.s` | `%lld -dylib -o %t/foo.dylib %t/foo.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/main.o %t/main.s` | ...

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
- Assertion prefixes to watch: `DYNAMIC`, `DYNAMICSYM`, `NOTDYNAMIC`, `TWOLEVEL`, `TWOLEVELSYM`, `WEAKDEF`, `WEAKDEFSYM`, `TWOLEVELWEAK`, `TWOLEVELWEAKSYM`, `DYNAMIC-NOT`.
