# Research: sources/linux/tools/perf/util/arm64-frame-pointer-unwind-support.c

## Purpose
Provides an Arm64-specific helper for recovering the caller of a leaf frame when frame-pointer callchain recording lacks enough architectural registers.

## Important APIs/Data Structures
The exported API is `get_leaf_frame_caller_aarch64(struct perf_sample *sample, struct thread *thread, int usr_idx)`. Internally, `struct entries` stores up to two unwound instruction pointers. `SMPL_REG_MASK()` builds register masks for Arm64 perf registers. `get_leaf_frame_caller_enabled()` gates the feature on `CALLCHAIN_FP` mode and presence of the link register.

## Control Flow
The helper first checks whether frame-pointer mode and LR data are available. It snapshots the sample's register dump, fills cached PC from `sample->callchain->ips[usr_idx + 1]` if PC was not sampled, fills cached SP with zero if SP was not sampled, and calls `unwind__get_entries()` for two entries. It restores the original register dump before returning either the caller-ordered first or second entry, depending on `callchain_param.order`.

## Dependencies
It depends on callchain global configuration, perf sample register accessors from `event.h`, generic unwind support, and Arm64 perf register enum definitions from the architecture UAPI header.

## Integration Points
This helper is used by code that needs to patch or interpret Arm64 frame-pointer callchains. It bridges perf's generic unwinder with Arm64 register naming and callchain ordering.

## Risks
The function temporarily mutates cached sample registers, so restoring `old_regs` is critical. It assumes `usr_idx + 1` is valid in the callchain. Returning `ret` as a `u64` when unwinding fails can blur error values with addresses for callers that do not treat zero/nonzero carefully.

## Test/Build Signals
Build requires Arm64 perf register definitions and generic unwind support. Runtime signals include valid two-entry unwind results in frame-pointer mode and no change to the sample register dump after the helper returns.
