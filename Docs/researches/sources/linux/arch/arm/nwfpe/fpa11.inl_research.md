# Research: sources/linux/arch/arm/nwfpe/fpa11.inl

## Purpose
This inline helper header abstracts reads and writes to the trapped task’s general-purpose registers and CPSR while accounting for the PC semantics of undefined-instruction emulation.

## Important APIs/Data Structures
- `readRegister()` reads a user register from `struct pt_regs`, adjusting `PC` back by 4 bytes so PC-relative FPA instructions see the architecturally expected value.
- `writeRegister()` writes a value back into the saved register frame.
- `readCPSR()`, `writeCPSR()`, `readConditionCodes()`, and `writeConditionCodes()` provide condition-code access helpers.
- Uses `GET_USERREG()` and register-number constants from `fpmodule.h`.

## Control Flow
- Helpers are purely inline data accessors.
- The main subtlety is the `readRegister(REG_PC)` adjustment and the direct manipulation of `ARM_cpsr` in `writeConditionCodes()` to avoid aliasing issues.

## Dependencies
- Depends on `GET_USERREG()` from `fpa11.h`, register constants from [`sources/linux/arch/arm/nwfpe/fpmodule.h`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpmodule.h), and CPSR condition-code masks from surrounding headers.
- Includes a `__FPEM_TEST__` special case that forces `readConditionCodes()` to return zero in test mode.

## Integration Points
- Included by CPRT/CPDT/module code that needs to interpret or update the trapped task’s integer state.
- Essential to PC-relative load/store and comparison semantics in the emulator.

## Risks
- The PC adjustment is easy to miss but semantically critical; changing it would break PC-relative addressing in emulated instructions.
- Direct CPSR manipulation depends on exact `pt_regs` field semantics.
- As an inline header, bugs replicate across many translation units.

## Test/Build Signals
- Build signal is successful inlining into all emulator objects.
- Runtime validation is correct PC-relative FP load/store behavior and correct condition-code updates after comparisons.
- No standalone tests live in the file.

