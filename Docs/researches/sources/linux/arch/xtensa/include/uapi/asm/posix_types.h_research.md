# Research: sources/linux/arch/xtensa/include/uapi/asm/posix_types.h

## Purpose
- Defines Xtensa-specific base userspace scalar types before folding in the generic POSIX type set.

## Important APIs/Data Structures
- `__kernel_ipc_pid_t`, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ptrdiff_t`, and legacy `__kernel_old_*` typedefs.

## Control Flow
- The file establishes Xtensa's primitive widths and then includes `asm-generic/posix_types.h` to derive the rest of the public POSIX-facing type aliases.

## Dependencies
- Depends on the generic POSIX type header.

## Integration Points
- Used pervasively by exported Xtensa UAPI structs and libc headers.

## Risks
- Type-width mistakes here ripple through many unrelated ABIs, from IPC structs to signal and stat layouts.

## Test/Build Signals
- Build signal is successful UAPI compilation with no type conflicts.
