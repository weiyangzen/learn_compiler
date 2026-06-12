# Research: sources/linux/lib/raid/xor/arm/xor-neon-glue.c

## Purpose

Wraps the ARM NEON XOR implementation so SIMD instructions execute only inside the kernel NEON section.

## Important APIs and Data Structures

- Defines `xor_gen_neon()` wrapper and `xor_block_neon` template.
- Calls `xor_gen_neon_inner()` from `xor-neon.c`.

## Control Flow

- The core invokes `xor_gen_neon()`, which enters `kernel_neon_begin()`, calls the vectorized inner routine, and exits with `kernel_neon_end()`.
- All source-count chunking is handled by the inner `__DO_XOR_BLOCKS` routine.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/neon.h>` declarations pulled by `xor_arch.h`.

## Integration Points

- Registered by `arm/xor_arch.h` only when `CONFIG_KERNEL_MODE_NEON` and `cpu_has_neon()` are true.
- Separates FPU-state handling from the NEON-compiled translation unit.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Calling the inner routine directly would risk using NEON with kernel SIMD disabled.

## Test and Build Signals

- Build signal is successful ARM kernel-mode NEON configuration.
- Runtime signal is `xor_kunit` passing with boot-time selection or calibration including the `neon` template.
