# Research: sources/llvm-project/lld/test/MachO/common-symbol-coalescing.s

## Purpose
- Regression coverage for common symbol coalescing with linker options `-order_file`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-order_file`.
- Source-level symbols/directives include: `.comm _check_size, 1, 1`, `.comm _check_alignment, 1, 4`, `.comm _check_size, 2, 1`, `.comm _check_alignment, 2, 4`, `.comm _check_alignment, 16, 0`, `.comm _check_alignment, 14, 0`, `.comm _end_marker, 1`, `.comm _check_alignment, 2, 3`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `__DATA,__common`.
- FileCheck assertion families include: `CHECK`, `CHECK-LABEL`, `CHECK-DAG`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/same-size.s -o %t/same-size.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/smaller-size.s -o %t/smaller-size.o` | ...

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
- Assertion prefixes to watch: `CHECK`, `CHECK-LABEL`, `CHECK-DAG`.
