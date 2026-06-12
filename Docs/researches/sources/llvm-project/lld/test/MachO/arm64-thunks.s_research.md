# Research: sources/llvm-project/lld/test/MachO/arm64-thunks.s

## Purpose
- Regression coverage for arm64 branch-range thunk generation with linker options `-arch`, `-dead_strip`, `-lSystem`, `-U`, `-map`, `--icf=safe_thunks`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-otool`.
- Linker options under test include: `-arch`, `-dead_strip`, `-lSystem`, `-U`, `-map`, `--icf=safe_thunks`.
- Source-level symbols/directives include: `lselref1`, `lselref2`, `.globl _objc_msgSend`, `_objc_msgSend`, `.globl _fold_func_low_addr`, `_fold_func_low_addr`, `.globl _a`, `_a`, `.globl _b`, `_b`.
- Section or segment structures referenced include: `.section  __TEXT,__objc_methname,cstring_literals`, `.section  __DATA,__objc_selrefs,literal_pointers,no_dead_strip`, `.text`, `.subsections_via_symbols`, `.section __TEXT,__cstring`, `.section __TEXT,__lcxx_override,regular,pure_instructions`, `__DATA,__objc_selrefs`, `__TEXT,__objc_stubs`.
- FileCheck assertion families include: `CHECK`, `OBJC`, `MAP`, `OBJC-NEXT`, `MAP-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; mkdir %t` | `llvm-mc -filetype=obj -triple=arm64-apple-darwin %s -o %t/input.o` | `%lld -arch arm64 -dead_strip -lSystem -U _extern_sym -map %t/thunk.map -o %t/thunk %t/input.o --icf=safe_thunks` | `llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t/thunk | FileCheck %s` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Thunk tests are address-range-sensitive; changes in padding, ordering, or ICF can mask branch reachability regressions.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `OBJC`, `MAP`, `OBJC-NEXT`, `MAP-NEXT`.
