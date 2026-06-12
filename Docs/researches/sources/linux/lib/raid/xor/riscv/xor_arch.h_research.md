# Research: sources/linux/lib/raid/xor/riscv/xor_arch.h

## Purpose

Defines RISC-V XOR template registration with optional RVV acceleration.

## Important APIs and Data Structures

- Declares `xor_block_rvv`.
- `arch_xor_init()` registers generic scalar templates and conditionally the vector template.

## Control Flow

- Generic `8regs` and `32regs` are registered first.
- If `CONFIG_RISCV_ISA_V` and `has_vector()` are true, `rvv` is registered for selection.

## Dependencies

- Depends on `<asm/vector.h>` for runtime vector probing.
- Consumes generic templates from `xor_impl.h`.

## Integration Points

- Included by `xor-core.c` for RISC-V arch setup.
- Connects `xor-glue.c` and `xor.S` to the generic XOR dispatcher.

## Risks

- Feature probing must prevent vector execution on unsupported CPUs.
- Only non-prefetch scalar templates are registered here, so fallback coverage differs from some other architectures.

## Test and Build Signals

- Build signal is successful RISC-V scalar and vector configurations.
- Runtime signal is boot logs showing `rvv` only on vector-capable systems.
