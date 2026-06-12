# Research: sources/linux/tools/perf/arch/arm64/util/machine.c

## Purpose
- Adds the arm64 link register to perf's leaf-frame recording options so callchain reconstruction has a return-address register.

## Important APIs/Data Structures
- `arch__add_leaf_frame_record_opts()` mutates `struct record_opts`.
- `SMPL_REG_MASK()` builds a sampled-register bit for `PERF_REG_ARM64_LR`.

## Control Flow
- The helper ORs the LR bit into `opts->sample_user_regs`.
- There is no branching; behavior is deterministic for every call.

## Dependencies
- Depends on arm64 `perf_regs.h` for `PERF_REG_ARM64_LR`.
- Depends on `record.h` and the callchain helper declaration.

## Integration Points
- Called by generic callchain recording setup when leaf-frame data is needed.
- Improves user callchain unwinding by ensuring the return address register is sampled.

## Risks
- If the LR register number changes in UAPI without this header matching, the wrong bit would be sampled.
- Only LR is added; stack pointer or frame pointer requirements remain elsewhere.

## Test/Build Signals
- Build signal is successful arm64 perf compilation.
- Runtime signal is leaf-frame callchain samples containing the arm64 LR register bit.
