# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-spe.c

## Purpose
`ptrace-spe.c` implements the SPE embedded vector register regset, exposing EVR registers plus accumulator and status state.

## Important APIs/Data Structures
- `evr_active()`: exposes the regset only when `thread.used_spe` is set.
- `evr_get()` / `evr_set()`: transfer EVR array, `acc`, and `spefscr`.
- Uses `thread.evr`, `thread.acc`, and `thread.spefscr`.

## Control Flow
- Each entry flushes live SPE state with `flush_spe_to_thread(target)`.
- `evr_get()` writes the EVR array, then writes the contiguous `acc` and `spefscr` tail.
- `evr_set()` copies into `evr[]` first, then into `acc`/`spefscr`.
- `BUILD_BUG_ON` asserts `acc` and `spefscr` remain adjacent inside `thread_struct`.

## Dependencies
- Built only for `CONFIG_SPE`.
- Depends on SPE thread-state save helpers and regset copy primitives.

## Integration Points
- Registered in `ptrace-view.c` as `REGSET_SPE`.
- Used by `ptrace.c` for `PTRACE_GETEVRREGS` / `PTRACE_SETEVRREGS`.

## Risks
- ABI layout spans multiple thread-structure fields; if adjacency changes, the copy logic breaks.
- `used_spe` controls visibility, so stale usage tracking can affect whether user space sees the regset.

## Test/Build Signals
- The adjacency `BUILD_BUG_ON` is the key build-time signal.
- Kconfig gating and regset activation provide the main runtime validation.
