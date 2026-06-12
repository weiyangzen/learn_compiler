# Research: sources/linux/lib/raid/xor/powerpc/xor_vmx_glue.c

## Purpose

Wraps the PowerPC Altivec inner XOR implementation with preemption and Altivec state management.

## Important APIs and Data Structures

- Defines `xor_gen_altivec()` and `xor_block_altivec`.
- Calls `enable_kernel_altivec()`, `xor_gen_altivec_inner()`, and `disable_kernel_altivec()`.

## Control Flow

- The wrapper disables preemption, enables kernel Altivec, runs the inner dispatcher, disables Altivec, then re-enables preemption.
- The template is then registered by `powerpc/xor_arch.h` on capable CPUs.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/switch_to.h>`, `<linux/preempt.h>`, and `xor_vmx.h`.

## Integration Points

- Integrates Altivec state rules with the generic XOR static-call framework.
- Preemption disabling keeps the vector state enablement CPU-local.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Any early return or exception path between enable and disable would leave Altivec state inconsistent.
- Preemption and vector-state ordering must match PowerPC rules.

## Test and Build Signals

- Build signal is successful PowerPC Altivec linkage.
- Runtime signal is no vector-state warnings and correct `xor_kunit` output.
