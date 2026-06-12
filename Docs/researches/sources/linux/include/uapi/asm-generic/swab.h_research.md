# Research: sources/linux/include/uapi/asm-generic/swab.h

## Purpose
This header provides a generic byte-swap configuration hook. Its main role is deciding whether 32-bit architectures can implement 64-bit swaps through two 32-bit operations via `__SWAB_64_THRU_32__`.

## Important APIs and Data Structures
The only exported behavior is the possible definition of `__SWAB_64_THRU_32__`. There are no functions or structs. Downstream byte-swap helper headers use the macro to select an implementation strategy for 64-bit byte swapping.

## Control Flow
The preprocessor checks `__BITS_PER_LONG == 32`. On 32-bit builds, it defines `__SWAB_64_THRU_32__` when compiling with GCC outside strict ANSI mode or when building the kernel. On 64-bit builds it leaves the macro undefined.

## Dependencies
It includes `asm/bitsperlong.h` for `__BITS_PER_LONG`. It assumes compiler capability information through `__GNUC__`, `__STRICT_ANSI__`, and `__KERNEL__`.

## Integration Points
The file is used by generic Linux byte-order and byte-swap helpers that are visible to userspace and kernel builds. It affects generated code for endian conversion in UAPI consumers that include Linux headers directly.

## Risks
Incorrectly defining `__SWAB_64_THRU_32__` for a compiler without usable 64-bit integer support would break byte-swap compilation or produce wrong code. Leaving it undefined may be less optimal but should preserve correctness. The macro is implementation-selection ABI surface for headers, not a syscall ABI.

## Test and Build Signals
Signals include header compilation with GCC, strict ANSI userspace builds, 32-bit cross builds, and byte-order helper tests that exercise 64-bit swap macros.
