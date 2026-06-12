# Research: sources/linux/arch/x86/include/uapi/asm/mtrr.h

## Purpose
Defines the userspace ABI for configuring and querying x86 Memory Type Range Registers through the MTRR driver.

## Important APIs/Data Structures
Major interfaces are `struct mtrr_sentry`, `struct mtrr_gentry`, `struct mtrr_var_range`, `mtrr_type`, ioctl commands like `MTRRIOC_ADD_ENTRY` and `MTRRIOC_GET_PAGE_ENTRY`, and type constants such as `MTRR_TYPE_WRBACK` and `MTRR_TYPE_UNCACHABLE`.

## Control Flow
Userspace fills MTRR request structures and issues ioctls to add, set, delete, or query variable/fixed ranges. The header encodes page-based and byte-based variants plus MSR numbering helpers.

## Dependencies
Depends on Linux types, ioctl encoding, and errno definitions.

## Integration Points
Connects low-level cacheability policy management to userspace control tools on platforms where the MTRR interface is enabled.

## Risks
Cacheability configuration is hardware-sensitive; wrong ABI usage can degrade performance or destabilize device memory behavior. Legacy 32/64-bit compatibility of the structures also matters.

## Test/Build Signals
Build signal is userspace header export and optional MTRR driver support. Runtime signal is successful query/update of MTRR ranges where supported.
