# Research: sources/linux/lib/raid/xor/loongarch/xor_arch.h

## Purpose

Defines LoongArch XOR registration for generic, LSX, and LASX templates.

## Important APIs and Data Structures

- Declares `xor_block_lsx` and `xor_block_lasx`.
- `arch_xor_init()` registers generic 8/32-register variants and conditionally registers SIMD variants.

## Control Flow

- The generic implementations are always benchmark candidates.
- LSX and LASX are added only when their Kconfig symbols and runtime feature booleans are present.

## Dependencies

- Depends on `<asm/cpu-features.h>` for `cpu_has_lsx` and `cpu_has_lasx`.
- Consumes templates from `xor_impl.h`.

## Integration Points

- Included by `xor-core.c` on LoongArch.
- Lets calibration decide whether SIMD beats scalar on current microarchitectures.

## Risks

- The file intentionally avoids forcing SIMD; changing that policy could regress future or reduced cores.
- Runtime feature booleans must match the instructions emitted by `xor_simd.c`.

## Test and Build Signals

- Build signal is successful LSX/LASX conditional compilation.
- Runtime signal is boot benchmark logs including scalar and available SIMD templates.
