# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/copy_mc_64.S

## Purpose
Implements the 64-bit machine-check-tolerant copy loop variant used by the `copy_mc_64` validator.

## Important APIs/Data Structures
Exports `copy_mc_generic` through `_GLOBAL`, uses kernel-style register conventions, errno constants, and exception table entries for fault recovery.

## Control Flow
The routine copies from source to destination in size-tuned chunks and branches to exception/fixup paths to report uncopied bytes on faults.

## Dependencies
Depends on `linux/export.h`, `asm/ppc_asm.h`, `asm/errno.h`, and copyloops build macros remapping symbols to `test_copy_mc_generic`.

## Integration Points
Built with `validate.c` so the userspace harness can call the kernel-derived routine as `COPY_LOOP`.

## Risks
Assembly correctness depends on ABI register preservation and exception-table fixup layout. Machine-check behavior is difficult to model completely in userspace.

## Test/Build Signals
Build success emits `copy_mc_64`; runtime validation checks normal copy correctness and redzone preservation.
