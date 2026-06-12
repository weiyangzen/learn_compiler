# Research: sources/linux/drivers/media/dvb-frontends/s5h1420_priv.h

## Purpose

`s5h1420_priv.h` defines private symbolic register names for the S5H1420/PN1010 DVB-S demodulator implementation. It converts numeric register addresses into named constants used throughout `s5h1420.c`.

## Important APIs/Data Structures

- `enum s5h1420_register` lists control, PLL, QPSK, pre/post filter, loop, NCO, monitor, FEC, Viterbi, sync, MPEG, DiSEqC, RF, and error-counter registers.

## Control Flow

The header contains no runtime control flow. Its enum values are consumed by register read/write calls in tuning, status, DiSEqC, MPEG, and error-counter paths.

## Dependencies

It includes `<asm/types.h>` for kernel integer type availability, though this file itself only defines enum constants.

## Integration Points

The only intended consumer is `s5h1420.c`. The names make register programming in the demod driver more readable and tie higher-level operations such as symbol-rate programming, FEC configuration, and DiSEqC messaging to exact hardware addresses.

## Risks

Any incorrect enum value directly redirects hardware writes to the wrong register. The register list is partial and hardware-specific; adding features may still require raw numeric addresses if the enum is not extended carefully.

## Test/Build Signals

Compilation of `s5h1420.c` validates symbol availability. Runtime lock, DiSEqC, MPEG output, and BER/UCB behavior indirectly validate that the register constants match hardware expectations.
