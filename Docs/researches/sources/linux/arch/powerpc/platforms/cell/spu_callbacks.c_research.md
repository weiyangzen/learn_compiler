# Research: sources/linux/arch/powerpc/platforms/cell/spu_callbacks.c

## Purpose
- Provides the callback trampoline that lets SPU code request a restricted subset of PowerPC syscalls.
- Encapsulates the SPU-specific syscall table separate from the generic kernel syscall dispatch path.

## Important APIs/Data Structures
- `spu_syscall_table[]`: static dispatch table populated from `<asm/syscall_table_spu.h>`.
- `long spu_sys_callback(struct spu_syscall_block *s)`: exported entry point taking syscall number plus six arguments from SPU local-store state.

## Control Flow
- Validates `s->nr_ret` against the table size.
- Looks up the function pointer, emits a debug trace describing the request, and invokes the syscall with the six saved arguments.
- Returns `-ENOSYS` immediately for out-of-range syscall numbers.

## Dependencies
- Depends on `struct spu_syscall_block` from `<asm/spu.h>`.
- Depends on the SPU-specific syscall table header rather than the generic PowerPC syscall table.
- Uses Linux syscall prototypes and kallsyms/debug infrastructure only for dispatch and tracing.

## Integration Points
- `run.c` calls `spu_sys_callback()` from `spu_process_callback()` when an SPU program stops with the syscall stop code `0x2104`.
- The exported symbol allows other SPU support code to reuse the same dispatch policy.

## Risks
- The table is intentionally partial; unsupported syscalls degrade to `-ENOSYS`, so SPU runtime code must tolerate missing kernel services.
- There is no extra argument sanitation here beyond the chosen syscall table, so correctness depends on the table excluding unsafe entries.

## Test/Build Signals
- Not listed in `spufs/Makefile`; this file is part of the broader Cell platform build.
- The inclusion of `<asm/syscall_table_spu.h>` is the main build-time signal that the SPU syscall surface is generated/maintained centrally.
