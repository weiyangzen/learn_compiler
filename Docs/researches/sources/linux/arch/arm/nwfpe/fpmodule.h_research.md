# Research: sources/linux/arch/arm/nwfpe/fpmodule.h

## Purpose
This header provides numeric register-index constants used by the emulator’s register-access helpers when reading and writing `struct pt_regs` slots.

## Important APIs/Data Structures
- Defines constants such as `REG_PC`, `REG_LR`, `REG_SP`, `REG_CPSR`, and `REG_R0` through `REG_R10`.
- The constants are consumed by inline helpers in `fpmodule.inl` and `fpa11.inl`.

## Control Flow
- No runtime control flow; this is a pure constant-definition header.

## Dependencies
- Included by other NWFPE sources needing symbolic register indices.
- Assumes the ARM saved-register ordering used by the emulator’s `pt_regs` access patterns.

## Integration Points
- Forms part of the register-access contract for [`sources/linux/arch/arm/nwfpe/fpmodule.inl`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpmodule.inl) and [`sources/linux/arch/arm/nwfpe/fpa11.inl`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11.inl).

## Risks
- The duplicate `#define REG_R9 9` is harmless but highlights the manual nature of the file.
- If ARM `pt_regs` indexing changed without matching updates here, register access throughout the emulator would break.

## Test/Build Signals
- Build signal is successful inclusion by the inline helpers.
- Runtime validation is indirect: correct general-register reads/writes during emulation.
- No tests exist in this file.

