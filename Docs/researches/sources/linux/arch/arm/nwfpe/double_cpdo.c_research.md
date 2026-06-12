# Research: sources/linux/arch/arm/nwfpe/double_cpdo.c

## Purpose
This file implements double-precision CPDO arithmetic for the NetWinder floating-point emulator, translating FPA11 arithmetic opcodes into SoftFloat double-precision operations.

## Important APIs/Data Structures
- `DoubleCPDO(struct roundingData *roundData, const unsigned int opcode, FPREG *rFd)` is the exported dispatcher.
- `dyadic_double[]` and `monadic_double[]` are opcode-indexed function-pointer tables mapping arithmetic opcodes to SoftFloat helpers or local wrappers.
- Local wrappers such as `float64_rsf`, `float64_rdv`, `float64_mvf`, `float64_mnf`, and `float64_abs` implement reversed-subtract/divide and sign-bit transforms.
- Reads operand types from `FPA11->fType[]` and sources/results from `FPREG` unions.

## Control Flow
- `DoubleCPDO` decodes `Fm`, loads either an embedded constant or converts the source register into `float64` from single/double form.
- It derives the arithmetic-opcode index, then either loads `Fn` and performs a dyadic operation or applies a monadic operation to `Fm`.
- The result is written into `rFd->fDouble`; unsupported operand types or missing function-table entries cause a `0` return so the caller can treat the instruction as unimplemented.

## Dependencies
- Depends on `fpa11.h`, `softfloat.h`, and `fpopcode.h` for state layout, arithmetic helpers, and opcode macros.
- Used only within the wider CPDO dispatch path in [`sources/linux/arch/arm/nwfpe/fpa11_cpdo.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11_cpdo.c).

## Integration Points
- Called by `EmulateCPDO` after the latter selects the working precision.
- Uses constants sourced through `getDoubleConstant()` from the opcode helper header and SoftFloat conversion/arithmetic routines.

## Risks
- Operand-type conversion rules are subtle; incorrect promotion between single and double would change emulation semantics.
- The function-pointer tables intentionally map some architecturally questionable opcodes anyway, so compatibility expectations matter.
- Endianness-sensitive sign-bit manipulation in `mnf`/`abs` must remain correct.

## Test/Build Signals
- Build signal is successful compilation against SoftFloat APIs and FPA11 state types.
- Runtime validation is correct double-precision arithmetic, conversion, and special-value handling when CPDO instructions are trapped.
- Coverage likely comes indirectly from emulator tests or real workloads, not file-local tests.

