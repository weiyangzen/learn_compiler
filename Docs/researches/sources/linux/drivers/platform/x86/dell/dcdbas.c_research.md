# Research: sources/linux/drivers/platform/x86/dell/dcdbas.c

## Purpose
`dcdbas.c` is the Dell Systems Management Base Driver. It exposes a sysfs interface for userspace management tools to prepare SMI buffers, trigger Dell SMIs, and schedule host-control power actions at shutdown. It also exports SMI allocation/request helpers used by the Dell SMBIOS SMM backend.

## Important APIs/Data Structures
Global `struct smi_buffer smi_buf` stores the active SMI communication buffer. `dcdbas_smi_alloc()`, `dcdbas_smi_free()`, and `dcdbas_smi_request()` are exported. Sysfs attributes include `smi_data`, `smi_data_buf_size`, `smi_data_buf_phys_addr`, `smi_request`, and host-control knobs. `struct smi_cmd`, `struct apm_cmd`, and `struct smm_eps_table` come from `dcdbas.h`.

## Control Flow
`dcdbas_init()` registers a platform driver and platform device early with `subsys_initcall_sync`. `dcdbas_probe()` records the device, checks ACPI WSMT for a protected firmware buffer, sets a 32-bit coherent DMA mask, creates sysfs attributes, and registers a reboot notifier. Userspace writes payload bytes to `smi_data`, resizes the buffer if needed, and writes `smi_request` to clear, trigger calling-interface SMI, or trigger raw SMI. `dcdbas_smi_request()` validates the magic and executes the SMI on CPU 0. Shutdown host-control actions run from the reboot notifier.

## Dependencies
The driver depends on platform devices, DMA coherent allocation, ACPI WSMT parsing, DMI, low-level I/O port access, CPU hotplug read locking, SMP call helpers, sysfs, and reboot notifiers.

## Integration Points
`dell-smbios-smm.c` calls the exported SMI helpers and therefore depends on this module when SMM backend support is enabled. Userspace Dell management tools use the sysfs ABI documented outside this source file.

## Risks
This is a privileged firmware-call interface using raw SMI and I/O port operations. Buffer address constraints below 4GB are critical. WSMT mode switches from DMA allocation to firmware-provided `memremap` storage, which changes lifetime and address assumptions. The local source contains duplicate assignment in `host_control_action_store()` and a duplicated `check_eps_table()` declaration line, the latter being a likely compile failure.

## Test/Build Signals
Build requires x86 low-level I/O and platform driver support. Compile tests should catch the apparent duplicate function declaration. Runtime tests should verify sysfs creation, buffer resize/read/write, WSMT detection paths, CPU0 SMI dispatch, exported helper use by `dell-smbios-smm`, and cleanup without freeing firmware-owned WSMT buffers.
