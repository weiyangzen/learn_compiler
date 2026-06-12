# Research: sources/linux/drivers/irqchip/irq-qcom-mpm.c

## Purpose
This driver implements Qualcomm MSM Power Manager wakeup interrupt handling. It programs a vMPM memory window shared with RPM so wake-capable pins can wake the application processor from deep sleep.

## Important APIs/data structures
- `struct mpm_gic_map` maps MPM pins to GIC hwirqs.
- `struct qcom_mpm_priv` stores the vMPM base, pin map, hierarchical domain, mailbox channel, lock, and generic PM domain.
- `qcom_mpm_set_type()` programs rising, falling, and polarity vMPM registers and normalizes parent GIC types.
- `mpm_pd_power_off()` clears status and notifies RPM over mailbox before power collapse.

## Control flow
Probe reads pin count and pin-map pairs, maps RPM message RAM or local MMIO, clears all vMPM programming registers, initializes a generic PM domain, obtains the mailbox channel, creates a wakeup irq domain under the parent GIC, and requests the MPM wake IRQ. Child allocation handles the special `GPIO_NO_WAKE_IRQ` disconnect case, installs the MPM chip, maps pins to parent GIC hwirqs when available, and allocates parent IRQs. Resume-time handler scans enabled status bits and marks edge IRQs pending.

## Dependencies
The file depends on OF platform probing, hierarchical irq domains, Qualcomm IRQ wake flags, mailbox APIs, generic PM domains, GIC parent domains, and shared memory/MMIO access.

## Integration points
The `qcom,mpm` irqchip exposes a `DOMAIN_BUS_WAKEUP` domain and a PM domain provider. GPIO or device controllers can request MPM wake pins while normal interrupt delivery still flows through the GIC parent when mapped.

## Risks
Duplicate GIC hwirqs in `qcom,mpm-pin-map` are warned and skipped, leaving zeroed map entries that may later disconnect hierarchy. `qcom_mpm_handler()` assumes `irq_resolve_mapping()` returns a valid descriptor. Mailbox acquisition failure currently returns without removing the already-added genpd provider.

## Test/build signals
Build requires Qualcomm platform, mailbox, PM domain, and IRQ hierarchy support. Runtime signals are valid pin map parsing, successful mailbox request, wake domain creation with `DOMAIN_BUS_WAKEUP`, RPM notification during genpd power-off, and pending IRQ replay after deep sleep.
