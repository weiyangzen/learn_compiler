# Research: sources/linux/arch/powerpc/platforms/powernv/subcore.h

## Purpose
This header defines the synchronization protocol shared by the PowerNV subcore split implementation in C and assembly.

## Important APIs/Data Structures
- `SYNC_STEP_INITIAL`, `SYNC_STEP_UNSPLIT`, `SYNC_STEP_REAL_MODE`, and `SYNC_STEP_FINISHED` define the ordered state machine used by split participants.
- Under `CONFIG_SMP`, it declares `split_core_secondary_loop(u8 *state)` and `update_subcore_sibling_mask(void)`.
- Under non-SMP builds, `update_subcore_sibling_mask()` becomes an empty inline stub.

## Control Flow
The file itself contains no executable control flow, but its ordered constants are part of the live transition protocol. `subcore.c` waits until other CPUs' `split_state.step` reaches a given threshold, and `subcore-asm.S` stores `SYNC_STEP_REAL_MODE` when secondaries have safely switched out of virtual mode.

## Dependencies
- Shared by both assembler and C code, so it is guarded with `#ifndef __ASSEMBLER__`.
- Relies on `CONFIG_SMP` to decide whether to expose the secondary-loop symbol or only the no-op helper.

## Integration Points
- Included by `subcore.c` and `subcore-asm.S`.
- Encodes the contract used by the PowerNV CPU offline loop, split orchestration, and secondary real-mode transition.

## Risks
- The constants are ordered and compared with `<=`, so changing numeric values would silently break synchronization.
- Because it hides declarations behind `CONFIG_SMP`, callers must respect build-time stubbing in non-SMP configurations.

## Test/Build Signals
- Very small surface area: successful builds require both the C and assembly users to agree on the same step values.
- The presence of the non-SMP stub shows the intended compile-time behavior when split-core support is unavailable.
