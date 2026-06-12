# Research: sources/linux/drivers/irqchip/irq-riscv-aplic-msi.c

## Purpose
This file implements RISC-V APLIC MSI mode, forwarding wired interrupt sources as MSIs to an IMSIC parent domain.

## Important APIs/data structures
- `aplic_msi_template` defines the MSI-backed irq chip, MSI translation, descriptor setup, and domain metadata.
- `aplic_msi_write_msg()` converts a Linux MSI message into an APLIC target register value.
- `aplic_msi_irq_retrigger_level()` handles level-sensitive retriggering with `SETIPNUM_LE`.
- `aplic_msi_setup()` derives APLIC MSI address configuration from IMSIC global config and creates the device MSI domain.

## Control flow
Setup initializes common APLIC private state, obtains IMSIC global configuration, validates address-index field widths, computes the base PPN, enables APLIC MSI mode, ensures the device has an IMSIC MSI domain, then creates a device IRQ domain using the MSI template. Mask/unmask operations update both APLIC enable state and the parent MSI. EOI and set-type callbacks retrigger level-sensitive sources so still-asserted lines generate another MSI.

## Dependencies
The code depends on common APLIC helpers, IMSIC global configuration, Linux MSI domain APIs, OF or ACPI MSI domain discovery, SMP affinity parent helpers, and RISC-V AIA APLIC register layout.

## Integration points
`aplic_msi_setup()` is called by the common APLIC probe when firmware indicates MSI mode. It expects the IMSIC platform driver to provide a parent MSI domain and uses `DOMAIN_BUS_WIRED_TO_MSI` for wired interrupt consumers.

## Risks
MSI address decomposition must match IMSIC global geometry; incorrect guest, hart, or group bit widths fail setup or program wrong targets. The code defers probe if no MSI domain is available, so driver ordering matters. Zeroed MSI messages intentionally only clear target registers and do not update firmware elsewhere.

## Test/build signals
Runtime signals include successful IMSIC global config lookup, no field-width validation errors, created MSI device irq domain, info log with MSI base address, correct target register programming on MSI message writes, and repeated level-triggered interrupts while the source remains asserted.
