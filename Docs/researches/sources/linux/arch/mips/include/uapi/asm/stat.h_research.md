# Research: sources/linux/arch/mips/include/uapi/asm/stat.h

## Purpose
Defines the MIPS `struct stat` and `struct stat64` layouts for different ABIs, including the padding and timestamp field placement required for binary compatibility.

## Important APIs/Data Structures
Key data structures are `struct stat`, `struct stat64`, and `STAT_HAVE_NSEC`, with conditional layouts selected by `_MIPS_SIM` and `asm/sgidefs.h` ABI tags.

## Control Flow
The header branches by ABI (`ABI32`, `NABI32`, `ABI64`) and emits the exact layout for each case so the syscall layer and libc marshal inode metadata into the right userspace memory image.

## Dependencies
Depends on `linux/types.h` and `asm/sgidefs.h`. It is tightly coupled to filesystem syscalls, compat layers, glibc/musl wrappers, and the kernel's internal stat-copying helpers.

## Integration Points
Used whenever the kernel exposes file metadata to user space, including native and compat syscalls. User-space C libraries mirror these layouts in order to decode syscall results correctly.

## Risks
The padding around device IDs and timestamps is intentional ABI baggage. Seemingly harmless cleanup here would corrupt userspace field decoding across one or more MIPS ABIs.

## Test/Build Signals
Header compilation across O32/N32/N64 configurations is the main build signal. Runtime confidence comes from stat-family syscall tests that verify structure sizes, offsets, and nanosecond timestamp availability.
