# Research: sources/linux/arch/powerpc/platforms/cell/spufs/spu_save_crt0.S

## Purpose
- Provides the SPU-side assembly entry scaffold for context save.
- Saves all general-purpose registers before calling the C save routine.

## Important APIs/Data Structures
- Global `regs_spill` area shared with `spu_save.c`.
- `_start` entry and `exit` failure stop path.

## Control Flow
- `_start` stores GPRs 0-15 into `regs_spill`, then loops over GPRs 16-127 using a quadword-aligned self-updating store template.
- After spilling registers it initializes a minimal stack frame and branches to `main`.
- If `main` ever returns, `exit` executes `stop 0x0`, since normal completion should happen via `spu_stop(SPU_SAVE_COMPLETE)` inside `spu_save.c`.

## Dependencies
- Depends on SPU assembly conventions and constants from `<asm/spu_csa.h>`.
- Pairs directly with `spu_save.c`.

## Integration Points
- Linked with `spu_save.c` by the special Makefile rules to form the embedded save payload.
- Host-side context-switch logic depends on this assembly for the register-spill steps documented as “done by exit/main comments” in the C file.

## Risks
- Like the restore crt0, the save loop depends on exact alignment and instruction placement.
- Returning from `main` is treated as an error path, so host-side assumptions require the C sequence to terminate via stop-and-signal.

## Test/Build Signals
- Built only through the SPU cross-toolchain flow in `spufs/Makefile`.
- Correct register persistence across context switches is the practical runtime validation.
