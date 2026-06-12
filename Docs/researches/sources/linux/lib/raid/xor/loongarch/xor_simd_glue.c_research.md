# Research: sources/linux/lib/raid/xor/loongarch/xor_simd_glue.c

## Purpose

Wraps LoongArch LSX/LASX raw XOR kernels with kernel FPU state management and template objects.

## Important APIs and Data Structures

- `MAKE_XOR_GLUES(lsx)` and `MAKE_XOR_GLUES(lasx)` define inner dispatchers, public `xor_gen_*` wrappers, and `xor_block_*` templates.
- Uses `DO_XOR_BLOCKS` with `__xor_*_{2,3,4,5}` raw handlers.

## Control Flow

- The wrapper enters `kernel_fpu_begin()`, dispatches source buffers in groups up to four, and exits with `kernel_fpu_end()`.
- Conditional compilation emits only the templates enabled by CPU feature Kconfig.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/fpu.h>`, `<linux/sched.h>`, and `xor_simd.h`.

## Integration Points

- Registered by `loongarch/xor_arch.h` when runtime CPU features are available.
- Protects raw LSX/LASX code from direct generic-core invocation.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Missing FPU begin/end would corrupt vector state; nesting behavior depends on architecture FPU rules.

## Test and Build Signals

- Build signal is successful linkage with raw `__xor_lsx_*`/`__xor_lasx_*` symbols.
- Runtime signal is `xor_kunit` passing on LSX/LASX-capable systems.
