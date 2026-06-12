# Research: sources/linux/lib/raid/xor/arm/xor_arch.h

## Purpose

Defines ARM XOR template registration, including optional kernel-mode NEON.

## Important APIs and Data Structures

- Declares `xor_block_arm4regs`, `xor_block_neon`, and `xor_gen_neon_inner()`.
- `arch_xor_init()` registers scalar and generic templates, then conditionally registers NEON.

## Control Flow

- Initialization always registers `arm4regs`, `8regs`, and `32regs`.
- If kernel NEON is enabled and `cpu_has_neon()` is true, the NEON template is added for calibration.

## Dependencies

- Depends on `<asm/neon.h>` for NEON state and feature probing.
- Consumes generic templates from `xor_impl.h`.

## Integration Points

- Included by `xor-core.c` for ARM arch-specific setup.
- Coordinates scalar and NEON object files without forcing a single implementation.

## Risks

- Incorrect feature gating can execute NEON on unsupported CPUs or omit a faster implementation.
- Because benchmarking chooses among registered templates, registration order affects only temporary built-in defaults but still matters before calibration.

## Test and Build Signals

- Build signal is successful ARM XOR linkage for scalar-only and NEON configs.
- Runtime signal is boot logs measuring `arm4regs`, generic templates, and optionally `neon`.
