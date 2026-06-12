# Research: sources/linux/drivers/irqchip/irq-riscv-rpmi-sysmsi.c

## Purpose
This driver exposes RISC-V RPMI system MSIs as a wired-to-MSI irq domain. It configures system MSI state and target addresses by sending mailbox messages to RPMI firmware.

## Important APIs/data structures
- `struct rpmi_sysmsi_priv` stores device, mailbox client/channel, number of MSI lines, and ACPI GSI base.
- `rpmi_sysmsi_get_num_msi()` calls `RPMI_SYSMSI_SRV_GET_ATTRIBUTES`.
- `rpmi_sysmsi_set_msi_state()` enables, disables, or changes pending state for a system MSI.
- `rpmi_sysmsi_set_msi_target()` writes MSI address/data target information through firmware.

## Control flow
Probe allocates state, requests a mailbox channel, queries the number of system MSIs, handles ACPI GSI range setup when needed, ensures the device has an IMSIC MSI parent domain, and creates a device IRQ domain from `rpmi_sysmsi_template`. Mask/unmask callbacks update RPMI MSI state and delegate to the parent. MSI message writes program firmware target address/data unless the message is all zero.

## Dependencies
The file depends on RPMI mailbox message APIs, Linux MSI domains, IMSIC ACPI fwnode discovery, OF/ACPI firmware matching, platform devices, and RISC-V IMSIC parent domains.

## Integration points
The built-in platform driver matches OF `riscv,rpmi-system-msi` and ACPI `RSCV0006`. It uses `DOMAIN_BUS_WIRED_TO_MSI` so wired interrupt consumers can allocate firmware-backed system MSIs that ultimately target IMSIC.

## Risks
Mailbox client uses non-blocking settings while send helpers expect firmware responses; behavior depends on the RPMI mailbox implementation. Zeroed MSI messages are ignored rather than clearing firmware target state. Probe manually frees the mailbox channel on error, so new error paths must maintain cleanup.

## Test/build signals
Runtime signals include a positive system MSI count from firmware, successful device MSI domain configuration, `N system MSIs registered` log, mailbox success for mask/unmask and target writes, and valid ACPI GSI range update when firmware reports a different count.
