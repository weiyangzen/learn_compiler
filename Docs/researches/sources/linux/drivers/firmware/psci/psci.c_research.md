# Research: sources/linux/drivers/firmware/psci/psci.c

## Purpose
This file initializes and exposes the Arm PSCI firmware interface used for CPU bring-up, CPU hotplug, idle suspend, system suspend, poweroff, reboot, hibernation poweroff, and SMCCC discovery. It supports PSCI v0.1 device-tree function IDs and PSCI v0.2+ standard function IDs through either SMC or HVC conduits.

## Important APIs/Data Structures
The central public object is `struct psci_operations psci_ops`, populated with PSCI callbacks for version, CPU suspend/off/on, migrate, affinity info, and migration type. `psci_conduit`, `invoke_psci_fn`, `resident_cpu`, `psci_cpu_suspend_feature`, `psci_system_reset2_supported`, and `psci_system_off2_hibernate_supported` hold global firmware capability state. Exported/externally used helpers include `psci_dt_init()`, `psci_acpi_init()`, `psci_set_osi_mode()`, `psci_power_state_is_valid()`, `psci_has_osi_support()`, `psci_tos_resident_on()`, and `get_psci_0_1_function_ids()`.

## Control Flow
DT initialization matches `arm,psci`, `arm,psci-0.2`, or `arm,psci-1.0`, reads the `method` property, selects SMC or HVC, and then either records legacy v0.1 function IDs or probes PSCI version with `PSCI_VERSION`. ACPI initialization selects the conduit from ACPI flags and follows the same v0.2+ probe path. Version 1.x setup discovers SMCCC version, CPU suspend features, system suspend, warm reset via `SYSTEM_RESET2`, hibernation off via `SYSTEM_OFF2`, resident Trusted OS migration state, and KVM hypervisor services.

Runtime calls are thin wrappers around `invoke_psci_fn()` that translate PSCI return codes into Linux errno values. CPU idle uses `psci_cpu_suspend_enter()` to choose direct CPU suspend for retention states or `cpu_suspend()` with `psci_suspend_finisher()` for context-losing states. Reboot and poweroff are wired through a restart notifier and `pm_power_off`.

## Dependencies
The file depends on Arm SMCCC invocation helpers, DT/ACPI discovery, CPU idle/suspend architecture hooks, reboot and sys-off infrastructure, debugfs, KVM hypervisor service discovery, and PSCI UAPI constants.

## Integration Points
Architecture boot code calls `psci_dt_init()` or `psci_acpi_init()`. CPU hotplug and idle paths consume `psci_ops`. The SMCCC subsystem is initialized through `arm_smccc_version_init()`, and KVM service discovery is triggered via `kvm_init_hyp_services()`. Optional debugfs exposes `/sys/kernel/debug/psci` feature state.

## Risks
Incorrect conduit selection breaks every PSCI call. Firmware returning malformed migration CPU IDs can misidentify the Trusted OS resident CPU. OSI mode changes affect platform idle coordination and must match firmware expectations. Reboot paths assume that `SYSTEM_RESET2` support is accurately reported. In this local snapshot, previously suspected duplicated declarations are not present in the numbered source view, but any merge artifact in this file would be high impact because it is early boot firmware code.

## Test/Build Signals
Build coverage requires `CONFIG_ARM_PSCI_FW` and architecture PSCI users. Useful runtime signals are boot logs reporting PSCI and SMCCC versions, successful CPU hotplug, suspend/resume, reboot, poweroff, optional hibernation, and debugfs feature output. Firmware failures usually appear as PSCI errno translations, boot-time warnings, or CPU hotplug/suspend failures.
