# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/dso_handle.cpp

## Purpose
Validates CRT-provided `__dso_handle` behavior indirectly by building one translation unit twice: once into a shared object that owns a global C++ object and once into an executable that calls into that shared object. The expected output proves the shared object's global constructor initialized state before the executable call and that its destructor runs at unload/exit time.

## Important APIs/Data Structures
`C()` is exported from the `CRT_SHARED` build and called by the executable build; `struct A` has a constructor that sets global `G` and a destructor that prints `~A()`; `main()` exists only in the non-`CRT_SHARED` build. The file relies on C++ global initialization/finalization, not a compiler-rt arithmetic builtin.

## Control Flow
Lit compiles `%s` twice with different preprocessor state, links `%tshared.o` into `%t.so` with `%crti`, `%crtbegin`, `%crtend`, and `%crtn`, then links the executable against the shared object using `%crt1`. Runtime control enters `main()`, calls shared `C()`, prints the initialized boolean as `1`, and later observes `A::~A()` via FileCheck.

## Dependencies
Depends on the compiler-rt CRT test substitutions, a working C++ compiler/linker, libc/libstdc++/libgcc link inputs, dynamic linking, and FileCheck. It is gated by `crt` and is unsupported on ARM/AArch64 targets in this test file.

## Integration Points
Integrated through LLVM lit using the file-local `RUN:` directives and compiler-rt test substitutions. Its output is consumed by the test harness rather than by production code.

## Risks
The test is sensitive to platform-specific CRT object ordering, dynamic loader destructor timing, `-nostdlib` link composition, and target support for non-PIE executable links. Failures may indicate missing CRT pieces rather than a source-level C++ error.

## Test/Build Signals
Run command(s): `%clangxx -g -fno-exceptions -DCRT_SHARED -c %s -fPIC -o %tshared.o`; `%clangxx -g -fno-exceptions -c %s -fPIC -o %t.o`; `%clangxx -g -shared -o %t.so -nostdlib %crti %crtbegin %tshared.o %libstdcxx %libc -lm %libgcc %crtend %crtn`; `%clangxx -g -o %t -fno-pic -no-pie -nostdlib %crt1 %crti %crtbegin %t.o %libstdcxx %libc -lm %libgcc %t.so %crtend %crtn`; `%run %t 2>&1 | FileCheck %s`. Feature requirements: `crt`. Unsupported filters: `target={{(arm|aarch64).*}}`.
