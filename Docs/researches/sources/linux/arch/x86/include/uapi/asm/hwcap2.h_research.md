# Research: sources/linux/arch/x86/include/uapi/asm/hwcap2.h

## Purpose
Defines x86 `AT_HWCAP2` feature bits exposed to userspace via ELF auxiliary vectors.

## Important APIs/Data Structures
The visible ABI is `HWCAP2_RING3MWAIT` and `HWCAP2_FSGSBASE`.

## Control Flow
No code is present. The kernel sets these bits when building auxv state, and userspace libraries inspect them to select fast paths or decide whether particular instructions are safe to use.

## Dependencies
Includes `<linux/const.h>` for bit macros.

## Integration Points
Connects kernel CPU-feature detection with userspace capability probing in loaders, JITs, and libraries.

## Risks
Exposing a bit incorrectly can cause userspace to execute unsupported instructions or miss available optimizations. Because the contract is userspace ABI, bit values must remain stable.

## Test/Build Signals
Build signal is header export. Runtime signal is correct auxv reporting and userspace feature probing.
