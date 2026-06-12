# Research: sources/linux/lib/raid/xor/arm64/xor_arch.h

## Purpose

Defines ARM64 XOR initialization and CPU-feature based template registration.

## Important APIs and Data Structures

- Declares `xor_block_neon` and `xor_block_eor3`.
- `arch_xor_init()` registers generic templates and one SIMD template when available.

## Control Flow

- Initialization registers `8regs` and `32regs` unconditionally.
- If NEON is present, it registers `eor3` on SHA3-capable CPUs; otherwise it registers plain `neon`.

## Dependencies

- Depends on `<asm/simd.h>` for `cpu_has_neon()` and `cpu_have_named_feature(SHA3)`.
- Consumes `xor_impl.h` generic templates.

## Integration Points

- Included by `xor-core.c` for ARM64-specific policy.
- Controls whether the benchmark sees scalar, NEON, or eor3 choices.

## Risks

- Feature misdetection can cause illegal instructions or miss a higher-throughput template.
- Only one SIMD template is registered, so benchmarking cannot compare `neon` versus `eor3` on SHA3 machines.

## Test and Build Signals

- Build signal is ARM64 XOR object linkage with and without SHA3 support.
- Runtime signal is boot log registration/selection and successful KUnit parity tests.
