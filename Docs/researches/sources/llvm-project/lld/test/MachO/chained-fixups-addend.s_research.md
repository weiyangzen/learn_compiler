# Research: sources/llvm-project/lld/test/MachO/chained-fixups-addend.s

## Purpose
- Regression coverage for chained fixups with addends with linker options `-lSystem`, `-dylib`, `-L%t`, `-ldylib`, `-fixup_chains`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `\`, `FileCheck`, `--check-prefixes=IMPORT-ADDEND,COMMON`, `-D#%x,REBASE=0x100001000`.
- Linker options under test include: `-lSystem`, `-dylib`, `-L%t`, `-ldylib`, `-fixup_chains`.
- Source-level symbols/directives include: `.globl _dysym`, `_dysym`, `.globl _dysym, _local`, `_local`.
- Section or segment structures referenced include: `.data`.
- FileCheck assertion families include: `CHECK`, `IMPORT`, `COMMON`, `COMMON-NEXT`, `IMPORT-ADDEND`, `IMPORT-ADDEND64`, `IMPORT-ADDEND-NEXT`, `IMPORT-ADDEND64-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/dylib.s -o %t/dylib.o` | `%lld -lSystem -dylib %t/dylib.o -o %t/libdylib.dylib` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/main.s -o %t/main.o --defsym ADDEND=0` | ...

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
- Assertion prefixes to watch: `CHECK`, `IMPORT`, `COMMON`, `COMMON-NEXT`, `IMPORT-ADDEND`, `IMPORT-ADDEND64`, `IMPORT-ADDEND-NEXT`, `IMPORT-ADDEND64-NEXT`.
