# Research: sources/linux/arch/arm/nwfpe/single_cpdo.c

## Purpose
This file implements single-precision CPDO arithmetic for the NetWinder floating-point emulator.

## Important APIs/Data Structures
- `SingleCPDO(struct roundingData *roundData, const unsigned int opcode, FPREG *rFd)` is the exported arithmetic dispatcher.
- `dyadic_single[]` and `monadic_single[]` are opcode-indexed function-pointer tables mapping FPA arithmetic opcodes to SoftFloat single-precision helpers and local sign/identity wrappers.
- Operands are read from `FPA11->fpreg[]` when the source type is `typeSingle`, or from encoded constants via `getSingleConstant()`.

## Control Flow
- The dispatcher decodes `Fm`, loads either a constant or a single-precision register value, then extracts the arithmetic-opcode index.
- For dyadic instructions it validates that `Fn` is also single precision and calls the corresponding dyadic helper.
- For monadic instructions it calls the matching unary helper.
- Unsupported operand types or missing opcode-table entries return `0` to signal failure.

## Dependencies
- Depends on `fpa11.h`, `softfloat.h`, and `fpopcode.h`.
- Called by the generic CPDO dispatcher in [`sources/linux/arch/arm/nwfpe/fpa11_cpdo.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11_cpdo.c).

## Integration Points
- Provides the single-precision execution backend used after high-level CPDO precision selection.
- Uses SoftFloat arithmetic primitives and constant decoding from the opcode helper layer.

## Risks
- Single-precision operations are numerically simpler than mixed-precision paths, but type-tag validation still matters; accepting non-single operands would violate emulator rules.
- The opcode tables include some “should not be implemented” mappings for compatibility, so spec-vs-compat expectations matter.

## Test/Build Signals
- Build signal is successful compilation with SoftFloat single-precision APIs available.
- Runtime validation is correct emulation of single-precision arithmetic and unary transforms.
- No standalone tests are embedded here.

