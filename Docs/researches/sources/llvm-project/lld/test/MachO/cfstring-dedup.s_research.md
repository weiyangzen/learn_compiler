# Research: sources/llvm-project/lld/test/MachO/cfstring-dedup.s

## Purpose
- Regression coverage for CFString literal deduplication with linker options `-dylib`, `--icf=all`, `-framework`, `-no-deduplicate-symbol-strings`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, `llvm-strings`.
- Linker options under test include: `-dylib`, `--icf=all`, `-framework`, `-no-deduplicate-symbol-strings`.
- Source-level symbols/directives include: `L_.str.0`, `L_.str`, `L__unnamed_cfstring_`, `_named_cfstring`, `l_.ustr`, `L__unnamed_cfstring_.2`, `.globl  _foo1, _foo1_utf16, _named_foo1`, `_foo1`, `_foo1_utf16`, `_named_foo1`.
- Section or segment structures referenced include: `.section  __DATA,__cfstring`, `.section  __TEXT,__ustring`, `.text`, `.subsections_via_symbols`, `__TEXT,__text`, `__DATA,__cfstring`, `__TEXT,__ustring`.
- FileCheck assertion families include: `CHECK`, `LITERALS`, `CHECK-DEDUP`, `CHECK-NO-DEDUP`, `CHECK-DEDUP-NOT`, `CHECK-NO-DEDUP-NOT`, `CHECK-NEXT`, `CHECK-DAG`, `LITERALS-NEXT`, `LITERALS-EMPTY`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/foo1.s -o %t/foo1.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/foo2.s -o %t/foo2.o` | `%lld -dylib --icf=all -framework CoreFoundation %t/foo1.o %t/foo2.o -o %t/foo` | ...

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
- Assertion prefixes to watch: `CHECK`, `LITERALS`, `CHECK-DEDUP`, `CHECK-NO-DEDUP`, `CHECK-DEDUP-NOT`, `CHECK-NO-DEDUP-NOT`, `CHECK-NEXT`, `CHECK-DAG`, `LITERALS-NEXT`, `LITERALS-EMPTY`.
