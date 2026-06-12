# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/aix_ifunc.c

## Purpose
This file tests the AIX ifunc section contract between Clang-generated objects and compiler-rt's PowerPC ifunc initialization support. It verifies that the compiler and runtime agree on the named section used to enumerate ifunc entries.

## Important APIs/Data Structures
- `__attribute__((ifunc("foo_resolver"))) int foo();`: declares an indirect function whose resolver is `foo_resolver`.
- `static int my_foo()`: implementation returned by the resolver.
- `static void *foo_resolver()`: resolver that returns the address of `my_foo`.
- FileCheck patterns inspect `__start___ifunc_sec` and `__stop___ifunc_sec` symbols.

## Control Flow
At source level, `main` calls `foo()`, which should resolve to `my_foo` and return `5`. The lit test does not run the executable; it builds `a.out`, runs `llvm-nm --numeric-sort`, and uses FileCheck to validate that the ifunc section start and stop symbols are separated by exactly one entry. The expected distance is `8` bytes on 32-bit and `16` bytes on 64-bit because the section entry is modeled as two pointer-sized fields.

## Dependencies
- `REQUIRES: target={{.*aix.*}}` restricts this to AIX targets.
- The compile uses `%clang_builtins`, `%librt`, and `-fno-integrated-as`.
- `llvm-nm -Xany --numeric-sort` and `FileCheck` are part of the validation pipeline.
- The runtime-side behavior is tied to compiler-rt's PowerPC ifunc initialization section naming.

## Integration Points
This is an ABI/toolchain integration test rather than a numeric builtin test. It links compiler output, assembler behavior, compiler-rt startup support, object-file section symbols, and LLVM test tooling.

## Risks
- The test is sensitive to section name changes and to the exact representation size of ifunc metadata.
- Because it validates symbol distances instead of executing `foo`, it specifically protects the section enumeration contract, not resolver call semantics.
- Any extra ifunc introduced into the program or linked runtime path could alter the expected section span.

## Test/Build Signals
A passing run shows `llvm-nm` output where `__stop___ifunc_sec` is `ADDR+8` for 32-bit PowerPC AIX or `ADDR+16` for PowerPC64 AIX. FileCheck failure indicates a compiler/runtime section-contract mismatch.
