# Research: sources/linux/arch/x86/kernel/cpu/mtrr/legacy.c

## Purpose
This file provides selection and suspend/resume support for non-generic legacy MTRR backends on 32-bit x86. It picks the vendor-specific `mtrr_ops` implementation for AMD K6, Centaur, or Cyrix CPUs and registers a syscore saver/restorer for those backends.

## Important APIs/Data Structures
- `mtrr_set_if()`: chooses `amd_mtrr_ops`, `centaur_mtrr_ops`, or `cyrix_mtrr_ops` based on CPU vendor/features.
- `struct mtrr_value`: cached base/size/type snapshot for one legacy range.
- `mtrr_save()` / `mtrr_restore()`: syscore callbacks that snapshot and replay legacy ranges.
- `mtrr_register_syscore()`: allocates the cache and registers the syscore hooks.

## Control Flow
`mtrr_bp_init()` in `mtrr.c` calls `mtrr_set_if()` when generic architectural MTRRs are unavailable. Later, during subsystem finalization, `mtrr_register_syscore()` installs suspend/resume callbacks so legacy backends can restore their registers after resume by looping over `mtrr_if->get()` and `mtrr_if->set()`.

## Dependencies
- Depends on CPU feature detection, `mtrr.h`, syscore infrastructure, and the legacy backend `mtrr_ops` definitions from `amd.c`, `centaur.c`, and `cyrix.c`.

## Integration Points
- Bridges `mtrr.c` to the legacy vendor backends on 32-bit systems.
- Supplies the only suspend/resume path for CPUs “without MTRR” in the generic architectural sense.

## Risks
- The file assumes such legacy CPUs “seem to not support SMP”; if that assumption is wrong, save/restore semantics could be insufficient.
- If the wrong backend is chosen, all subsequent MTRR programming goes through the wrong register encoding.
- Syscore restore blindly replays only non-zero-size ranges, so stale metadata would matter.

## Test/Build Signals
- Build signal: only present on `CONFIG_X86_32`.
- Runtime signal: successful backend selection is indirect through later MTRR operations and suspend/resume behavior.
- Structural signal: absence of a generic MTRR backend is required for this code path to matter.
