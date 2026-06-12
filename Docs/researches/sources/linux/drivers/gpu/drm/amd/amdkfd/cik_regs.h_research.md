# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cik_regs.h

## Purpose

This header defines CIK-era register-field helper macros used by AMDKFD queue, memory, MQD, and doorbell programming. It provides bit encoders and default field values for scratch/LDS bases, memory attributes, HQD state, IB behavior, scheduling quantum, read-pointer controls, queue control, and GRBM index access.

## Important APIs/Data Structures

- `PRIVATE_BASE(x)` and `SHARED_BASE(x)` encode scratch and LDS base fields.
- `PTR32`, `ALIGNMENT_MODE(x)`, `DEFAULT_MTYPE(x)`, and `APE1_MTYPE(x)` configure address/memory behavior.
- `MTYPE_CACHED_NV`, `MTYPE_CACHED`, and `MTYPE_NONCACHED` define valid memory types for default and APE1 fields.
- `DEFAULT_CP_HQD_PERSISTENT_STATE`, `PRELOAD_REQ`, and `MQD_CONTROL_PRIV_STATE_EN` define HQD/MQD setup bits.
- `DEFAULT_MIN_IB_AVAIL_SIZE`, `IB_ATC_EN`, `PQ_ATC_EN`, and `NO_UPDATE_RPTR` configure IB and packet-queue behavior.
- `QUANTUM_EN`, `QUANTUM_SCALE_1MS`, and `QUANTUM_DURATION(x)` encode queue scheduling quantum fields.
- `RPTR_BLOCK_SIZE(x)`, `MIN_AVAIL_SIZE(x)`, `DEFAULT_RPTR_BLOCK_SIZE`, and `DEFAULT_MIN_AVAIL_SIZE` define queue read-pointer and availability defaults.
- `DOORBELL_OFFSET(x)`, `DOORBELL_EN`, `PRIV_STATE`, `KMD_QUEUE`, `AQL_ENABLE`, and `GRBM_GFX_INDEX` support queue and register programming.

## Control Flow

- This file has no runtime control flow. Callers compose register values by OR-ing these constants and field encoders.
- The macros are intended to feed low-level register writes in CIK KFD queue setup paths.

## Dependencies

- No includes are required beyond the preprocessor and integer context of callers.
- Semantics depend on CIK hardware register layouts and the AMDKFD queue programming model.

## Integration Points

- CIK MQD manager and device queue manager code can use these helpers to initialize compute queues.
- Doorbell programming uses `DOORBELL_OFFSET()` and `DOORBELL_EN`.
- Queue scheduling uses the quantum macros.
- Register-instance selection can use `GRBM_GFX_INDEX`.

## Risks

- Shift-only macros do not mask input values. Oversized inputs can overwrite adjacent fields.
- Defaults such as `DEFAULT_CP_HQD_PERSISTENT_STATE` and `DEFAULT_MIN_AVAIL_SIZE` encode hardware assumptions that may not generalize to later ASICs.
- Memory-type and ATC bits affect address translation/cache behavior; incorrect combinations can cause faults or incoherent access.

## Test/Build Signals

- Build signal: consumers should compile without needing additional declarations from this header.
- Queue bring-up signal: CIK queues should map, doorbell, and execute AQL packets with these field values.
- Fault signal: bad memory type, ATC, or pointer-update settings would surface as queue hangs, invalid memory faults, or missing write-pointer/read-pointer progress.
