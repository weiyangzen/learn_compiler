# Research: sources/llvm-project/lld/test/MachO/bind-opcodes.s

## Purpose
- Regression coverage for Mach-O bind opcode streams with linker options `-O2`, `-dylib`, `-lSystem`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `%lld`, `obj2yaml`, `FileCheck`, `%lld-watchos`, `llvm-objdump`.
- Linker options under test include: `-O2`, `-dylib`, `-lSystem`.
- Source-level symbols/directives include: `.globl _foo, _bar`, `_foo`, `_bar`, `.globl _main`, `_main`.
- Section or segment structures referenced include: `.data`, `.text`.
- Relocation names asserted or exercised include: `R_ULEB`, `R_IMM_SCALED`.
- FileCheck assertion families include: `CHECK`, `CHECK32`, `BIND`, `CHECK-NEXT`, `CHECK32-NEXT`, `BIND-NEXT`, `BIND-EMPTY`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; split-file %s %t` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/foo.s -o %t/foo.o` | `llvm-mc -filetype=obj -triple=x86_64-apple-darwin --defsym PTR64=0 %t/test.s -o %t/test.o` | `%lld -O2 -dylib %t/foo.o -o %t/libfoo.dylib` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86, aarch64`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK32`, `BIND`, `CHECK-NEXT`, `CHECK32-NEXT`, `BIND-NEXT`, `BIND-EMPTY`.
- Relocation-sensitive signal includes: `R_ULEB`, `R_IMM_SCALED`.
