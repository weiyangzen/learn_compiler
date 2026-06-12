# Research: sources/linux/drivers/irqchip/irq-gic-v3-its-fsl-mc-msi.c

## Purpose
`irq-gic-v3-its-fsl-mc-msi.c` adds Freescale Management Complex bus MSI support on top of GICv3 ITS domains. It creates fsl-mc MSI domains for available ITS controllers and prepares DPRC allocations with the correct ICID-derived device ID.

## Important APIs/Data Structures
- `its_msi_irq_chip` delegates mask, unmask, EOI, and affinity to the parent MSI/GIC layers.
- `its_fsl_mc_msi_prepare()` validates fsl-mc DPRC devices and fills the ITS DeviceID scratchpad.
- `its_fsl_mc_msi_domain_info` describes the fsl-mc MSI domain.
- `its_fsl_mc_msi_init_one()` locates the parent ITS nexus domain and creates the fsl-mc domain.

## Control Flow
An early initcall scans OF ITS nodes marked `msi-controller` and ACPI MADT generic translator entries. For each ITS handle, it finds the matching DOMAIN_BUS_NEXUS parent with MSI info, then calls `fsl_mc_msi_create_irq_domain()`. During allocation prepare, only fsl-mc DPRC devices are accepted, the MC ICID is translated through OF MSI mapping or IORT, at least 32 power-of-two MSIs are requested, and the parent ITS prepare callback is invoked.

## Dependencies
The file depends on fsl-mc bus helpers, GICv3 ITS MSI domains, OF and ACPI/IORT translation, MSI domain APIs, and early initcall ordering after ITS domain availability.

## Integration Points
It integrates the Freescale MC bus with standard GIC ITS MSI delivery. OF matching uses `arm,gic-v3-its`; ACPI matching uses generic translator MADT entries.

## Risks
Only DPRC devices are accepted; other fsl-mc objects must allocate through their container. Missing ITS nexus domains produce logged errors but do not abort boot. Device ID translation differences between OF and ACPI are a key integration risk.

## Test/Build Signals
Runtime signals include `fsl-mc MSI: ... domain created`, successful DPRC MSI allocation, correct ICID-to-DeviceID mapping, and parent ITS vector allocation rounded to at least 32.
