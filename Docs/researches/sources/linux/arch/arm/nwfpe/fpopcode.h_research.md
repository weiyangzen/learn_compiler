# Research: sources/linux/arch/arm/nwfpe/fpopcode.h

## Purpose
This header defines the FPA11 instruction encoding model, opcode masks, field extractors, and inline helper functions used by the emulator to decode trapped floating-point instructions.

## Important APIs/Data Structures
- Documents the CPDT, CPDO, and CPRT instruction formats and the meaning of encoded fields like `Fn`, `Fd`, `Fm`, transfer length, register count, rounding mode, and destination size.
- Provides numerous masks and symbolic opcode constants used throughout the emulator dispatch code.
- Inline helpers such as `getExtendedConstant()`, `getDoubleConstant()`, `getSingleConstant()`, `getTransferLength()`, `getRegisterCount()`, `getRoundingPrecision()`, and `getDestinationSize()` turn raw opcodes into structured meaning.

## Control Flow
- There is no standalone runtime flow; the header is consumed by emulation code to decode instructions.
- The embedded comments act as the semantic reference for how the emulator interprets opcode fields.

## Dependencies
- Consumed by nearly every NWFPE source file.
- Depends on SoftFloat numeric types and the constant arrays declared in [`sources/linux/arch/arm/nwfpe/fpopcode.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpopcode.c).

## Integration Points
- Forms the shared decode contract across CPDO, CPDT, CPRT, and top-level dispatch code.
- Any change here has repo-wide impact across the emulator implementation.

## Risks
- This is effectively the ISA specification for the emulator. Incorrect masks or helper semantics would misdecode entire classes of instructions.
- The blend of documentation, constants, and inline functions makes review errors easy if architectural context is missing.

## Test/Build Signals
- Build signal is successful inclusion by all emulator translation units.
- Runtime validation is correct opcode classification and field decoding across the whole emulator.
- No local tests exist.

