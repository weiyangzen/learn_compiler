# Research: sources/llvm-project/bolt/test/X86/gotpcrelx.s

## Purpose
Checks BOLT handling of `R_X86_64_GOTPCRELX` and `R_X86_64_REX_GOTPCRELX` relocation relaxations across no-relax, PIE, and non-PIE links.

## Important APIs/Data Structures
The `_start` body includes GOTPCREL forms in call, load, movl-with-addend, test, cmp, and jmp instructions targeting `foo`; `foo` is a separate return-only function.

Source-level symbols observed: `_start`, `foo`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT's printed CFG and final objdump must show relaxed direct references where appropriate and preserved memory references where linker relaxation or PIE rules require them.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates X86 relocation decoding, linker relaxation awareness, BOLT relocation mode, lite relocation of only `foo`, and disassembly validation.

## Risks
Incorrect relaxation can change indirect calls/jumps into invalid direct references or lose addends in data-style GOTPCREL operands.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-linux %s -o %t.o`
- `RUN: ld.lld %t.o -o %t.exe -q`
- `RUN: ld.lld %t.o -o %t.pie.exe -q -pie`
- `RUN: ld.lld %t.o -o %t.no-relax.exe -q --no-relax`
- `RUN: llvm-bolt %t.exe --relocs -o %t.out --print-cfg --print-only=_start \`
- `RUN:   2>&1 | FileCheck --check-prefix=BOLT %s`
- `RUN: llvm-bolt %t.pie.exe -o %t.null --print-cfg --print-only=_start \`
- `RUN:   2>&1 | FileCheck --check-prefix=PIE-BOLT %s`

Representative check anchors:
- The test is primarily success/failure driven rather than FileCheck-anchor driven.

