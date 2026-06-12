# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/base.c

## Purpose
Provides common PMU subdevice construction, lifecycle, Falcon queue setup, message dispatch, fan-control policy, and helper wrappers.

## Important APIs/Data Structures
Exports `nvkm_pmu_fan_controlled`, `nvkm_pmu_pgob`, `nvkm_pmu_send`, `nvkm_pmu_ctor`, and `nvkm_pmu_new_`. Uses `struct nvkm_pmu`, `struct nvkm_pmu_fwif`, Falcon command/message queues, workqueue state, mutexes, waitqueues, and completion `wpr_ready`.

## Control Flow
Constructor initializes the subdev, locks, work/wait state, loads firmware interface via `nvkm_firmware_load`, constructs the Falcon at `0x10a000`, and creates HPQ/LPQ/MSGQ queues. Init/fini/intr dispatch to function-table callbacks. Receive work invokes `func->recv`; send validates PMU and delegates to `func->send`.

## Dependencies
Depends on private PMU definitions, core firmware loader, Falcon queue APIs, timer/wait primitives, and generation-specific PMU function tables.

## Integration Points
All generation constructors call `nvkm_pmu_new_` or `nvkm_pmu_ctor`. Other subsystems call PMU send and PGOB wrappers and query fan-control policy.

## Risks
Firmware load failure aborts construction. Queue construction is sequential, and destructor must clean any initialized queues. Fan-control policy depends on whether internal PMU firmware is loaded.

## Test/Build Signals
Build requires Falcon and firmware symbols. Runtime signals include successful firmware selection, Falcon queue creation, PMU init/fini callbacks, and send/receive behavior.
