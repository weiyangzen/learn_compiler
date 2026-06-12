# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_sysfs_rl.c

## Purpose
Implements the rate-limiting sysfs frontend that stores pending SLA parameters and dispatches add/update/remove/get operations into the RL core.

## Important APIs/Data Structures
Public lifecycle helpers are `adf_sysfs_rl_add` and `adf_sysfs_rl_rm`; user-facing attributes include `rp`, `id`, `cir`, `pir`, `srv`, `cap_rem`, and write-only `sla_op`.

## Control Flow
Attribute stores parse user input and save it into `rate_limiting->user_input` under an RW semaphore. `sla_op` acts as the execution trigger: it matches `add`, `update`, `rm`, `rm_all`, or `get`, then calls the corresponding RL core function while holding the write lock so the input snapshot is stable. Add initializes default parent/type assumptions for user-created leaf SLAs; `cap_rem` queries remaining budget for a selected service.

## Dependencies
Depends on the RL core API, service enablement checks, sysfs helpers, and the `adf_rl_interface_data` structure from `adf_rl.h`.

## Integration Points
Created during `adf_rl_start` and removed during RL stop.

## Risks
The split between parameter staging and operation execution means user-visible state can be partially updated before a failing operation. Locking prevents races inside one device, but operational semantics still require userspace to understand the staged-input model.

## Test/Build Signals
Successful sysfs group creation, expected SLA IDs returned after add/get, and policy-correct failure codes are the key signals.
