# Research: sources/linux/include/linux/mfd/intel_pmc_bxt.h

## Purpose
This header defines the shared state and helper API for Intel Broxton PMC MFD support. It focuses on Global Configuration Register access, S0ix telemetry counters, and the no-reboot configuration bit.

## Important APIs/Data Structures
Register offsets include `PMC_GCR_PMC_CFG_REG` and telemetry deep/shallow S0ix registers. `PMC_CFG_NO_REBOOT_EN` is the primary field mask. `struct intel_pmc_dev` stores the parent device, SCU IPC pointer, GCR MMIO base, spinlock for GCR serialization, and optional telemetry resource. APIs are `intel_pmc_gcr_read64`, `intel_pmc_gcr_update`, and `intel_pmc_s0ix_counter_read`, with `-ENOTSUPP` stubs when disabled.

## Control Flow
When `CONFIG_MFD_INTEL_PMC_BXT` is enabled, consumers call helper APIs to serialize GCR reads or masked updates and read S0ix counters. Otherwise the inline stubs report unsupported operations.

## Dependencies
The header assumes `struct device`, `struct intel_scu_ipc_dev`, `spinlock_t`, MMIO, and resource types are visible through implementation includes.

## Integration Points
PMC platform drivers and child functionality use this state to coordinate SCU IPC, GCR register changes, and low-power residency telemetry.

## Risks
GCR access must be serialized with `gcr_lock`; bypassing helper APIs risks races. Stubs returning `-ENOTSUPP` should be handled by consumers without treating telemetry as zero.

## Test/Build Signals
Build signals include configured and unconfigured PMC builds. Runtime signals include stable GCR readback, correct masked updates to no-reboot behavior, and nondecreasing S0ix counter values.
