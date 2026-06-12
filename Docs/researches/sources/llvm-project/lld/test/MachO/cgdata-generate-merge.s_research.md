# Research: sources/llvm-project/lld/test/MachO/cgdata-generate-merge.s

## Purpose
- Regression coverage for cgdata generation and merge behavior. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-cgdata`, `od`, `tr`, `sed`, `s/^[`, `s/[`, `s/^/0x/'`, `llvm-mc`, `%no-arg-lld`.
- Source-level symbols/directives include: `IndexOperandHashes`, `_data`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.section __DATA,__llvm_merge`, `.text`, `__DATA,__llvm_merge`.
- FileCheck assertion families include: `CHECK`, `STRIP`, `STRIP-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-cgdata --convert --format binary %t/raw-1.cgtext -o %t/raw-1.cgdata` | `echo -n "s/<RAW_BYTES>/" > %t/raw-1-sed.txt` | `od -t x1 -j 32 -An %t/raw-1.cgdata | tr -d '\n\r\t' | sed 's/[ ][ ]*/ /g; s/^[ ]*//; s/[ ]*$//; s/[ ]/,0x/g; s/^/0x/' >> %t/raw-1-sed.txt` | ...

## Dependencies
- Lit feature gates: `# UNSUPPORTED: system-windows`, `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `STRIP`, `STRIP-NOT`.
