# Research: sources/linux/arch/xtensa/include/uapi/asm/types.h

## Purpose
- Defines the Xtensa userspace base integer model and helper macros for unsigned-long constants in C and assembly.

## Important APIs/Data Structures
- Includes `asm-generic/int-ll64.h` and defines `__XTENSA_UL()` / `__XTENSA_UL_CONST()` helpers.

## Control Flow
- C and assembler builds get different macro expansions so the same headers can express address-sized constants safely in both contexts.

## Dependencies
- Depends on the generic `int-ll64` type model.

## Integration Points
- Used by many Xtensa UAPI and internal headers that need width-stable integer aliases or literal helpers.

## Risks
- Type-model mistakes here have very broad ABI consequences across both kernel-internal and exported header consumers.

## Test/Build Signals
- Build signal is consistent compilation of C and assembly sources that include the header.
