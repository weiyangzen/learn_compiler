# Research: sources/linux/arch/arm/nwfpe/fpa11_cpdo.c

## Purpose
This file is the precision-selection and post-conversion layer for CPDO arithmetic instructions in the NetWinder floating-point emulator.

## Important APIs/Data Structures
- `EmulateCPDO(const unsigned int opcode)` is the exported dispatcher.
- It delegates actual arithmetic to `SingleCPDO`, `DoubleCPDO`, or `ExtendedCPDO` after inspecting operand types.
- Uses `FPA11->fType[]`, destination register pointers, and `struct roundingData` to manage working precision and exception propagation.

## Control Flow
- The dispatcher first decodes the destination precision with `getDestinationSize()` and rejects invalid destinations.
- It initializes rounding state, determines the working precision from destination type plus source-register types (unless the opcode is monadic or uses a constant), and selects the matching precision-specific backend.
- If the backend succeeds, it writes the destination type tag and, when necessary, converts the computed result from working precision back to the requested destination precision.
- Any accumulated SoftFloat exception flags are raised through `float_raise()` before returning.

## Dependencies
- Depends on `fpa11.h`, `fpopcode.h`, the precision-specific CPDO files, and SoftFloat conversion functions.
- Extended-precision conversion paths are gated by `CONFIG_FPE_NWFPE_XP`.

## Integration Points
- Called from `EmulateAll()` in [`sources/linux/arch/arm/nwfpe/fpa11.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11.c).
- Bridges high-level opcode decoding and low-level precision-specific arithmetic implementations.

## Risks
- Working-precision promotion rules are central to numerical correctness; choosing too small a working type loses precision.
- The file performs both dispatch and post-conversion, so it is a common site for type-tag mismatches.
- Exception propagation relies on every backend updating `roundData.exception` consistently.

## Test/Build Signals
- Build signal is successful compilation against all enabled precision backends.
- Runtime validation is correct mixed-precision CPDO behavior and exception raising.
- No dedicated tests are present here.

