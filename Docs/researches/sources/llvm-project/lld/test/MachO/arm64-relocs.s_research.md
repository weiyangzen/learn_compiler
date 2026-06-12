# Research: sources/llvm-project/lld/test/MachO/arm64-relocs.s

## Purpose
- Regression coverage for arm64 relocation encoding with linker options `-dylib`, `-arch`, `-lSystem`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-dylib`, `-arch`, `-lSystem`.
- Source-level symbols/directives include: `.globl _foo, _bar, _baz, _quux`, `_foo`, `_bar`, `_baz`, `_quux`, `_ptr_1`, `_ptr_2`.
- Section or segment structures referenced include: `.text`, `.data`, `.section __DATA_CONST,__const`, `.subsections_via_symbols`, `__DATA_CONST,__const`, `__TEXT,__text`, `__DATA,__data`.
- Relocation names asserted or exercised include: `R_1`, `R_2`, `ARM64_RELOC_BRANCH26`, `ARM64_RELOC_ADDEND`, `ARM64_RELOC_PAGE21`, `ARM64_RELOC_PAGEOFF12`, `ARM64_RELOC_UNSIGNED`.
- FileCheck assertion families include: `CHECK`, `CHECK-LABEL`, `CHECK-DAG`, `CHECK-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=arm64-apple-darwin %s -o %t.o` | `%lld -dylib -arch arm64 -lSystem -o %t %t.o` | `llvm-objdump --syms %t > %t.objdump` | `llvm-objdump --no-print-imm-hex --macho -d --section=__const %t >> %t.objdump` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK-LABEL`, `CHECK-DAG`, `CHECK-NEXT`.
- Relocation-sensitive signal includes: `R_1`, `R_2`, `ARM64_RELOC_BRANCH26`, `ARM64_RELOC_ADDEND`, `ARM64_RELOC_PAGE21`, `ARM64_RELOC_PAGEOFF12`, `ARM64_RELOC_UNSIGNED`.
