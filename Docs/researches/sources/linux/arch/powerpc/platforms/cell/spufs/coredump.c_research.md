# Research: sources/linux/arch/powerpc/platforms/cell/spufs/coredump.c

## Purpose
- Adds Cell/SPU-specific ELF core-note generation on top of normal Linux process coredumps.
- Walks open `spufs` context directories and serializes selected context files as `NT_SPU` notes.

## Important APIs/Data Structures
- `spufs_ctx_note_size()`: computes note storage required for one SPU context.
- `coredump_next_context()`: iterates current process FDs, selecting `spufs_context_fops` directories that are not `SPU_CREATE_NOSCHED`.
- `spufs_arch_write_note()`: writes one named SPU sub-artifact into the coredump stream using `spufs_coredump_read[]`.
- Public hooks: `spufs_coredump_extra_notes_size()` and `spufs_coredump_extra_notes_write()`.

## Control Flow
- The size function iterates contexts, acquires each in saved form, sums note headers plus rounded payload sizes, then releases.
- The write function repeats the iteration and emits one ELF note per `spufs_coredump_read[]` entry.
- `spufs_arch_write_note()` either invokes a custom dump callback or formats scalar getters as hexadecimal strings.

## Dependencies
- Relies on `spufs_context_fops` and `spufs_coredump_read[]` from `file.c`.
- Uses VFS FD iteration helpers, ELF note structures, and generic coredump emit/align helpers.
- Requires `spu_acquire_saved()` from `context.c` to freeze each context image.

## Integration Points
- `spu_syscalls.c` exposes these helpers to generic ELF coredump code through its wrapper functions.
- `file.c` controls exactly which synthetic files are included by populating `spufs_coredump_read[]`.

## Risks
- The logic depends on open file descriptors; an SPU context with no open directory FD will not contribute notes even if it exists.
- A failure on one context short-circuits the dump iteration, which can truncate SPU metadata for later contexts.
- `SPU_CREATE_NOSCHED` contexts are intentionally skipped, so dump completeness depends on context mode.

## Test/Build Signals
- Only built when `CONFIG_COREDUMP` is enabled in `spufs/Makefile`.
- A successful coredump should contain `NT_SPU` notes with names like `SPU/<fd>/regs` and `SPU/<fd>/mem`.
