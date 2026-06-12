# Research: sources/llvm-project/bolt/test/X86/dynamic-relocs-on-entry.s

## Purpose
Checks that BOLT rewrites dynamic relocations that target a secondary entry point inside a function.

## Important APIs/Data Structures
The assembly defines function `chain` with label `Label`, `_start` that jumps through a data pointer, and `.data` symbol `.Lfoo` containing `.quad Label`.

Source-level symbols observed: `_start`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
The binary is linked as PIE, BOLT rewrites it, and readelf/objdump verify the `R_X86_64_RELATIVE` relocation's addend matches the relocated `Label` address where `retq` is emitted.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates BOLT function-entry handling, dynamic relocation rewriting, and disassembly of symbols with internal labels.

## Risks
The risk is normalizing the relocation to the parent function start rather than the actual secondary entry label.

## Test/Build Signals
Primary RUN directives:
- `RUN: %clang %cflags -fPIC -pie %s -o %t.exe -nostdlib -Wl,-q`
- `RUN: llvm-bolt %t.exe -o %t.bolt > %t.out.txt`
- `RUN: llvm-readelf -r %t.bolt >> %t.out.txt`
- `RUN: llvm-objdump --disassemble-symbols=chain,Label %t.bolt >> %t.out.txt`
- `RUN: FileCheck %s --input-file=%t.out.txt`

Representative check anchors:
- `CHECK: Relocation section '.rela.dyn' at offset 0x{{.*}} contains 1 entries:`
- `CHECK: {{.*}} R_X86_64_RELATIVE [[#%x,ADDR:]]`
- `CHECK: <Label>:`
- `CHECK-NEXT: [[#ADDR]]: c3 retq`

