# Research: sources/linux/tools/arch/x86/include/uapi/asm/bitsperlong.h

## Purpose
`bitsperlong.h` defines the x86 user ABI value for `__BITS_PER_LONG`, selecting 64 for normal x86_64 and 32 for i386 or x32 ILP32.

## Important APIs/Data Structures
- `__BITS_PER_LONG` is set to `64` when `__x86_64__` is defined and `__ILP32__` is not.
- Otherwise `__BITS_PER_LONG` is set to `32`.
- The header then includes `asm-generic/bitsperlong.h` for generic derivations.

## Control Flow
There is no runtime control flow. Preprocessor conditionals choose the ABI word size at compile time.

## Dependencies
- Depends on compiler-defined architecture macros.
- Includes `asm-generic/bitsperlong.h`.
- Uses Linux UAPI include guards and syscall-note licensing.

## Integration Points
- User-space tools and exported headers use this to size masks and long-based ABI fields.
- It distinguishes x32 from normal x86_64, which is essential for syscall ABI correctness.
- Downstream generic headers derive additional constants from `__BITS_PER_LONG`.

## Risks
- Misdetecting x32 as 64-bit changes user ABI structure and mask sizes.
- Removing the generic include can break consumers expecting generic helpers.
- Tool builds that define unusual architecture macros can get the wrong value.

## Test/Build Signals
- Compile checks should verify `__BITS_PER_LONG` under i386, x86_64, and x32-style macro sets.
- ABI tests should compare structure sizes that depend on `long`.
- Successful inclusion by UAPI consumers is the baseline build signal.
