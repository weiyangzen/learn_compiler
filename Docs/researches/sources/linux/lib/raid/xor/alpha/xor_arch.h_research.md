# Research: sources/linux/lib/raid/xor/alpha/xor_arch.h

## Purpose

Defines Alpha XOR template registration and the EV6 fast-path policy.

## Important APIs and Data Structures

- Exports `xor_block_alpha` and `xor_block_alpha_prefetch` to the core.
- `arch_xor_init()` calls `implver()` and either `xor_force()` or `xor_register()`.

## Control Flow

- On EV6, `arch_xor_init()` forces the prefetch implementation without benchmarking.
- On other Alpha implementations it registers generic 8/32-register templates plus Alpha assembly templates for calibration.

## Dependencies

- Depends on `<asm/special_insns.h>` for `implver()` and `IMPLVER_EV6`.
- Consumes the generic templates declared by `xor_impl.h`.

## Integration Points

- Included directly by `xor-core.c` when `CONFIG_XOR_BLOCKS_ARCH` is enabled for Alpha.
- Controls which implementation becomes visible to the static-call dispatcher.

## Risks

- Forcing the wrong template would bypass the benchmark and could regress both performance and correctness if the CPU lacks the assumed behavior.
- The header is included inside a C file, so symbols and init annotations must remain compatible with that include style.

## Test and Build Signals

- Build signal is successful Alpha XOR object linkage.
- Runtime signal is the boot message automatically using `alpha_prefetch` on EV6 or measuring all registered templates elsewhere.
