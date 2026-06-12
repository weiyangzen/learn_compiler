# Research: sources/linux/arch/arm/nwfpe/extended_cpdo.c

## Purpose
This file implements extended-precision (80-bit) CPDO arithmetic for the NetWinder floating-point emulator when `CONFIG_FPE_NWFPE_XP` is enabled.

## Important APIs/Data Structures
- `ExtendedCPDO(struct roundingData *roundData, const unsigned int opcode, FPREG *rFd)` is the exported dispatcher.
- `dyadic_extended[]` and `monadic_extended[]` are opcode-indexed dispatch tables backed by SoftFloat `floatx80_*` routines and local sign/identity wrappers.
- Operands are loaded from `FPA11->fpreg[]` and promoted from single/double to `floatx80` when needed.

## Control Flow
- The dispatcher decodes `Fm`, resolves constants or register operands, and promotes them into `floatx80` according to the source type.
- It decodes the arithmetic opcode and either performs a dyadic operation using `Fn` plus `Fm` or a monadic transform on `Fm` alone.
- The result is stored in `rFd->fExtended`, and unsupported source types or missing opcode-table entries cause a failure return.

## Dependencies
- Depends on `fpa11.h`, `softfloat.h`, and `fpopcode.h`.
- Built only when extended-precision support is selected and referenced by [`sources/linux/arch/arm/nwfpe/fpa11_cpdo.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11_cpdo.c).

## Integration Points
- Called by the generic CPDO dispatcher when the working type resolves to `typeExtended`.
- Uses extended constants supplied through the opcode helpers and the SoftFloat 80-bit arithmetic implementation.

## Risks
- Extended precision expands the state space and conversion paths, making NaN/rounding behavior easy to get subtly wrong.
- This file is only compiled under one config, so regressions can hide in common builds.
- Sign/exponent manipulation on the `floatx80` layout must match SoftFloat’s struct definition exactly.

## Test/Build Signals
- Build signal is successful compilation when `CONFIG_FPE_NWFPE_XP=y`.
- Runtime validation is correct 80-bit arithmetic and conversions in emulated FPA instructions.
- No direct tests are embedded here.

