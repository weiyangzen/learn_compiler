# Research: sources/llvm-project/bolt/test/X86/frame-opt-lea.s

## Purpose
Ensures the frame optimizer does not remove caller-saved register spills when aliasing through `lea` makes the stack slot observable.

## Important APIs/Data Structures
The test has `_start` saving `%r13` to `-0x08(%rbp)`, passing that address to `foo` via `leaq`, then reloading `%r13`; fdata marks `_start` hot.

Source-level symbols observed: `foo`, `_start`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
With `-frame-opt=all`, BOLT must report deleting zero loads/stores, and objdump must still show the store, `leaq`, call, and reload sequence.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates frame optimization, stack-slot alias analysis, profile-guided optimization, and final binary disassembly.

## Risks
If aliasing is underestimated, BOLT can remove a necessary spill/reload and change program behavior after the call through the stack pointer alias.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown \`
- `RUN:   %s -o %t.o`
- `RUN: link_fdata %s %t.o %t.fdata`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q -nostdlib`
- `RUN: llvm-bolt %t.exe -relocs -o %t.out -data %t.fdata \`
- `RUN:     -frame-opt=all -simplify-conditional-tail-calls=false \`
- `RUN:     -lite=0 -eliminate-unreachable=false | FileCheck %s`

Representative check anchors:
- `CHECK: BOLT-INFO: FOP deleted 0 load(s) (dyn count: 0) and 0 store(s)`
- `CHECK-OBJDUMP: <_start>:`
- `CHECK-OBJDUMP: movq    %rdi, %r13`
- `CHECK-OBJDUMP-NEXT: movq    %r13, -0x8(%rbp)`
- `CHECK-OBJDUMP-NEXT: leaq`
- `CHECK-OBJDUMP-NEXT: callq`
- `CHECK-OBJDUMP-NEXT: movq    -0x8(%rbp), %r13`

