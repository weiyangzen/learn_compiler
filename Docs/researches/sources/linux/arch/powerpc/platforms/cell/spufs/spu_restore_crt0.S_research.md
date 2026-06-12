# Research: sources/linux/arch/powerpc/platforms/cell/spufs/spu_restore_crt0.S

## Purpose
- Provides the SPU-side entry/exit assembly scaffold for context restore.
- Sets up a minimal stack frame, calls restore `main()`, then restores all 128 GPRs and terminates with a restore-complete stop sequence.

## Important APIs/Data Structures
- Global `regs_spill` storage sized as `SIZEOF_SPU_SPILL_REGS`.
- `_start`, `exit`, and `exit_fini` labels.
- Runtime-modifiable stop instruction trailer beginning at `exit_fini`.

## Control Flow
- `_start` zeroes the backchain, initializes SPU stack pointer near 16 KiB, allocates a minimal frame, and branches to `main`.
- `exit` restores registers 16-127 in a loop using self-updating instruction fetch, then restores registers 0-15 from `regs_spill`.
- `exit_fini` defaults to `stop SPU_RESTORE_COMPLETE` followed by zero stops; `spu_restore.c` may rewrite these instructions before reaching this point.

## Dependencies
- Depends on SPU assembly ABI and constants from `<asm/spu_csa.h>`.
- Pairs directly with `spu_restore.c`, which expects `regs_spill` and `exit_fini` to exist.

## Integration Points
- Linked with `spu_restore.c` by `spufs/Makefile` into the embedded restore payload.
- Host-side restore logic depends on this assembly to perform the GPR restore steps omitted from the C file.

## Risks
- The restore loop relies on exact alignment and instruction layout comments warn that `restore_reg_insts` must remain quadword aligned.
- Any change to the `exit_fini` layout can break the self-modification done in `spu_restore.c`.

## Test/Build Signals
- Built only through the SPU cross-toolchain flow.
- Correct embedding into the restore binary and successful resumption of full GPR state are the effective runtime signals.
