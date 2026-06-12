# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_rl.c

## Purpose
Implements the QAT rate-limiting subsystem, including SLA object management, hierarchy/budget validation, hardware assignment of roots/clusters/leaves, firmware programming, and sysfs lifecycle.

## Important APIs/Data Structures
Major public APIs are `adf_rl_init/start/stop/exit`, SLA CRUD helpers (`adf_rl_add_sla`, `adf_rl_update_sla`, `adf_rl_get_sla`, `adf_rl_remove_sla`, `adf_rl_remove_sla_all`), capability query, and token-conversion helpers for PCIe bandwidth, AE cycles, and slice tokens.

## Control Flow
Init validates hardware RL parameters and allocates `struct adf_rl`. Start confirms firmware capability bits, programs token bucket granularity CSRs, asks firmware for slice counts, creates default root/cluster nodes per enabled service, and adds the sysfs interface. SLA add/update validates user input, allocates or looks up nodes, resolves parents, checks ring-pair availability and service compatibility, checks budget constraints, assigns parent mappings in CSRs, sends firmware admin add/update commands, then updates remaining budgets and local tables. Removal reverses those steps, including firmware delete and hardware mapping cleanup. Stop removes sysfs and frees SLA memory; exit frees the subsystem container.

## Dependencies
Depends on hardware RL metadata in `struct adf_rl_hw_data`, admin RL messaging, CSR access, service enablement/config helpers, and the RL sysfs frontend.

## Integration Points
Lifecycle is driven from `adf_init.c`. User operations arrive through `adf_sysfs_rl.c`, and firmware programming details are delegated to `adf_rl_admin.c`.

## Risks
This file mixes user-driven state, firmware state, and hardware CSR state. Budget accounting, parent-child hierarchy enforcement, and ring-pair ownership must stay perfectly synchronized or the device can end up with inconsistent local vs firmware RL state.

## Test/Build Signals
Successful default-node creation, sysfs availability, sensible remaining-capacity reads, and accepted/rejected SLA updates matching policy are the core runtime signals.
