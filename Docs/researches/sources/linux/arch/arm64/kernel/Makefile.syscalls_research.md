# Research: sources/linux/arch/arm64/kernel/Makefile.syscalls

## Purpose
- Configures the ARM64 syscall-table generation inputs.

## Important APIs/data structures
- `syscall_abis_32 +=` leaves the 32-bit ABI list empty in this file.
- `syscall_abis_64 += renameat rlimit memfd_secret` names extra ABI variants handled by the generator.
- `syscalltbl = arch/arm64/tools/syscall_%.tbl` points the generator at the ARM64 syscall table source pattern.

## Control flow
- Kbuild's syscall-generation machinery reads these variables to decide which syscall table sources to process.

## Dependencies
- Depends on the common syscall generation scripts and on the ARM64 `syscall_%.tbl` files.

## Integration points
- Links the ARM64 architecture directory to the generic generated-syscall infrastructure.

## Risks
- Wrong ABI lists or a bad table path generate incorrect syscall headers without touching runtime code directly.

## Test/build signals
- Generated syscall header diffs and successful syscall-header builds are the clearest signals.
