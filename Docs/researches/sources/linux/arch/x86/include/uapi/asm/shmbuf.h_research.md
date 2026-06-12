# Research: sources/linux/arch/x86/include/uapi/asm/shmbuf.h

## Purpose
Defines x86 SysV shared-memory ABI structures.

## Important APIs/Data Structures
The key local structures are `struct shmid64_ds` and `struct shminfo64`.

## Control Flow
Declarative only. Kernel and userspace exchange shared-memory segment metadata using these layouts.

## Dependencies
Includes `asm-generic/shmbuf.h`, `asm/ipcbuf.h`, and `asm/posix_types.h`.

## Integration Points
Supplies the x86 architecture-specific ABI form for SysV shared memory statistics and info operations.

## Risks
Layout mistakes break shared-memory introspection and administration tools, especially across compat ABIs.

## Test/Build Signals
Build signal is successful header preprocessing. Runtime signal is correct SysV shared-memory metadata handling.
