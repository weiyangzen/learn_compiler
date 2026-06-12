# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_rl.h

## Purpose
Defines the rate-limiting object model, hardware parameter block, user-input container, SLA node structures, and the subsystem public API.

## Important APIs/Data Structures
Key data structures are `struct adf_rl_sla_input_data`, `struct adf_rl_hw_data`, `struct adf_rl`, and `struct rl_sla`; declarations cover RL lifecycle, SLA CRUD, capacity queries, and hardware token conversion helpers.

## Control Flow
Header only. The comments document the expected user-input fields per operation and the root/cluster/leaf hierarchy used by the implementation.

## Dependencies
Depends on Linux mutex/types support and service enums from `adf_cfg_services.h`.

## Integration Points
Shared by RL core, RL admin firmware helpers, and RL sysfs plumbing.

## Risks
The structure layouts are touched across multiple modules, so drift would be expensive. The fixed maxima (`RL_ROOT_MAX`, `RL_CLUSTER_MAX`, `RL_LEAF_MAX`) also encode assumptions about supported hardware topology.

## Test/Build Signals
Compilation across RL core/admin/sysfs and correct runtime hierarchy behavior validate the contract.
