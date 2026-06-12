# Research: sources/linux/drivers/platform/x86/amd/pmc/pmc.c

## Purpose
`pmc.c` is the core AMD Power Management Controller driver. It maps the PMC/SMU register window, sends SMU firmware commands, registers ACPI LPS0 S2Idle hooks, exposes debugfs/sysfs diagnostics, and applies suspend/resume workarounds.

## Important APIs/Data Structures
The core state is global `struct amd_pmc_dev pmc`. Important structures include `struct smu_metrics` and IP block maps `soc15_ip_blk`/`soc15_ip_blk_v2`. Key APIs are `amd_pmc_send_cmd()`, `acpi_register_lps0_dev()`, `pm_report_hw_sleep_time()`, `pm_report_max_hw_sleep()`, debugfs show functions, `amd_smn_read()`, and `devm_ioremap()`.

## Control Flow
Probe matches ACPI PMC IDs, validates the AMD root PCI device, rejects unsupported silicon, reads the SMU base address through SMN registers, maps the PMC window, initializes locking and IP metadata, registers S2Idle callbacks, initializes quirks, debugfs, MP1 STB, and optional MP2 STB. During S2Idle prepare/check/restore, it starts SMU logging, sends OS hint messages, writes STB markers, checks idle masks, dumps data, reports deepest-state residency, and applies restore quirks.

## Dependencies
The file depends on ACPI, PCI, AMD SMN/node helpers, suspend/LPS0, RTC, serio, debugfs, iopoll, and the PMC-private STB/quirk helpers.

## Integration Points
It binds ACPI IDs `AMDI0005` through `AMD0005`, exports sysfs `smu_fw_version` and `smu_program`, creates debugfs `amd_pmc` entries, calls quirk code from `pmc-quirks.c`, and calls STB helpers from `mp1_stb.c` and `mp2_stb.c`.

## Risks
The global `pmc` state assumes one PMC device. SMU command transport relies on response polling and correct message-port selection. Workarounds alter RTC alarm handling and IRQ1 wakeup, so bad quirk selection can affect wake behavior. Error paths after STB initialization must release the root PCI device correctly.

## Test/Build Signals
Runtime validation should cover ACPI probe, root PCI ID matching, SMU base mapping, successful `SMU_MSG_GETSMUVERSION`, S2Idle entry/restore callbacks, debugfs stats reads, idle-mask reads on supported CPUs, quirk activation by DMI, and MP1/MP2 STB debugfs behavior.
