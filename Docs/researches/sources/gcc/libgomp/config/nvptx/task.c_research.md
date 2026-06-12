# Research: sources/gcc/libgomp/config/nvptx/task.c

## Purpose
Provides NVPTX task-support integration only when soft-stack mode is enabled, while explicitly rejecting host-style target task execution on the device.

## Important APIs/Data Structures
- `gomp_target_task_fn(void *data)` is the only local function and is marked unreachable.
- Includes shared `../../task.c` inside `#ifdef __nvptx_softstack__`.

## Control Flow
- When compiled in soft-stack mode, the file contributes the generic task implementation but overrides `gomp_target_task_fn` with an unreachable stub because NVPTX is accelerator-only.
- Without `__nvptx_softstack__`, the whole file compiles away.

## Dependencies
- Includes `libgomp.h` and shared `../../task.c` under the feature guard.

## Integration Points
- Hooks NVPTX into the common task subsystem only for configurations that can support the necessary stack model.

## Risks
- Feature-gated inclusion means behavior differs sharply across NVPTX build modes.
- Any path that mistakenly tries to run a target task callback on device hits `__builtin_unreachable`.

## Test/Build Signals
- Build signal is whether `__nvptx_softstack__` is enabled and the generic task code compiles under that mode.
- Runtime signal is correct device task behavior in soft-stack configurations.
