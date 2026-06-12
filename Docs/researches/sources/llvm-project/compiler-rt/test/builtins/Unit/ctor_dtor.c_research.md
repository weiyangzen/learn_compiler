# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ctor_dtor.c

## Purpose
This startup integration test verifies constructor/destructor ordering around compiler-rt CRT frame registration hooks when linked with CRT startup objects.

## Important APIs/Data Structures
The file defines stand-in `__register_frame_info()` and `__deregister_frame_info()` functions that print markers. It defines `ctor()` with `__attribute__((constructor))`, `dtor()` with `__attribute__((destructor))`, a static `counter`, and `main()`.

## Control Flow
The lit commands compile the object with `-fno-use-init-array`, link manually with `%crt1`, `%crti`, `%crtbegin`, libc/libgcc, `%crtend`, and `%crtn`, then run through FileCheck. At runtime, frame registration should print before `main()`, constructor/destructor may appear depending on loader support for `DT_INIT`/`DT_FINI`, and frame deregistration should print after `main()`. The destructor decrements `counter` and aborts if constructor/destructor balance is wrong.

## Dependencies
Dependencies are `<stdio.h>`, `<stdlib.h>`, CRT startup objects, libc, libgcc, and FileCheck. Lit requires `crt`.

## Integration Points
This is a link/startup-order test rather than a pure builtin math test. It integrates compiler-rt's CRT object ordering with platform linker/runtime behavior.

## Risks
Output ordering depends partly on dynamic loader/libc support for `DT_INIT` and `DT_FINI`, which the FileCheck comments acknowledge. Manual `-nostdlib` linking is sensitive to target CRT availability and flags such as `-no-pie`.

## Test/Build Signals
FileCheck expects `__register_frame_info()`, then `main()`, then `__deregister_frame_info()` in order, with optional constructor/destructor lines around main if supported. Any abort or missing marker fails the run.
