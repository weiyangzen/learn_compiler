# Research: sources/linux/arch/arm/nwfpe/fpsr.h

## Purpose
This header defines the bit layout and symbolic constants for the FPA11 floating-point status register (FPSR) and control register (FPCR) used by the emulator.

## Important APIs/Data Structures
- Declares `typedef unsigned int FPSR` and `FPCR`.
- Defines masks and bit flags for system ID, trap-enable bits, system-control bits, cumulative exception flags, and FPCR status/control bits.
- Key values include `FP_EMULATOR`, `BIT_AC`, `BIT_IOE`, `BIT_DZE`, `BIT_IXC`, `BIT_ND`, and others used across module and emulation code.

## Control Flow
- No runtime control flow; the file is a shared bit-definition header.

## Dependencies
- Included by `fpa11.h`, arithmetic/exception code, and module glue.
- Semantics assume compatibility with the historic FPA11 programming model rather than VFP-style status registers.

## Integration Points
- Used by state initialization, status-register transfers, exception raising, and comparison flag handling throughout NWFPE.
- Closely tied to `float_raise()` in [`sources/linux/arch/arm/nwfpe/fpmodule.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpmodule.c).

## Risks
- These bits define architectural ABI behavior for the emulator; changing them would break userspace-visible semantics.
- Misusing strict-vs-full masks could cause incorrect signal/exception behavior.

## Test/Build Signals
- Build signal is successful inclusion everywhere the FPSR/FPCR is manipulated.
- Runtime validation is correct exception accumulation, trap enabling, and status-register transfer behavior.
- No direct tests exist.

