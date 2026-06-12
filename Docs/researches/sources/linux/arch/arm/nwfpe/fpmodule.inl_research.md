# Research: sources/linux/arch/arm/nwfpe/fpmodule.inl

## Purpose
This inline header centralizes access to the trapped task’s integer register file and condition-code bits for the NetWinder FP emulator.

## Important APIs/Data Structures
- `readRegister()` and `writeRegister()` access `struct pt_regs->uregs[]`.
- `readCPSR()`, `writeCPSR()`, `readConditionCodes()`, and `writeConditionCodes()` expose CPSR/condition flag manipulation.
- The helpers use `GET_USERREG()` from `fpa11.h` and register constants from `fpmodule.h`.

## Control Flow
- All helpers are straight-line inline accessors.
- `readRegister(REG_PC)` compensates for the undefined-instruction trap advancing PC, and `writeConditionCodes()` directly patches `ARM_cpsr` while masking off unrelated bits.

## Dependencies
- Depends on the task register-frame layout and condition-code masks available in the ARM environment.
- Included by CPDT/CPRT/module code that needs access to the trapped integer state.

## Integration Points
- Used throughout NWFPE for addressing calculations, status-register transfers, and FP exception/result interaction with normal ARM registers.
- Works in tandem with [`sources/linux/arch/arm/nwfpe/fpmodule.h`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpmodule.h).

## Risks
- Like `fpa11.inl`, this file is semantically sensitive to PC and CPSR conventions.
- Being an inline header, one bug propagates to many translation units.
- The distinction between `uregs[]` and `ARM_cpsr` access must remain correct.

## Test/Build Signals
- Build signal is successful inlining into all including sources.
- Runtime evidence is correct register transfer semantics and condition-code updates during emulation.
- No direct tests exist.

