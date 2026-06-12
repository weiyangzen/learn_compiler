# Research: sources/linux/rust/kernel/ioctl.rs

## Purpose
This file provides Rust const functions equivalent to Linux ioctl number construction and decoding macros from `asm-generic/ioctl.h`.

## Important APIs and Data Structures
- `_IOC(dir, ty, nr, size)` builds a raw ioctl command number after compile-time mask checks.
- `_IO(ty, nr)` builds an argumentless ioctl.
- `_IOR<T>`, `_IOW<T>`, and `_IOWR<T>` build read, write, and read-write ioctl numbers using `size_of::<T>()`.
- `_IOC_DIR`, `_IOC_TYPE`, `_IOC_NR`, and `_IOC_SIZE` decode fields from an ioctl number.

## Control Flow
Construction shifts each field into its UAPI-defined position and ORs the result. `build_assert!` ensures the provided direction, type, number, and size fit their masks. Decoding shifts right and masks out the requested field.

## Dependencies
The file depends on `uapi` constants for ioctl shifts/masks/direction bits and on `crate::build_assert`. It uses `core::mem::size_of` for typed ioctl payload sizes.

## Integration Points
Rust character/device drivers use these helpers to define ioctl command constants matching C ABI expectations. Decoding helpers can be used in dispatch logic or validation.

## Risks
The typed helpers encode Rust `size_of::<T>()`; ABI structs must have the same representation and layout expected by userspace. The file intentionally mirrors C macro naming and disables snake-case lint. Build assertions require constant-compatible arguments.

## Test/Build Signals
There are no local tests. Build signals are const-evaluation success and matching UAPI constants from generated bindings.
