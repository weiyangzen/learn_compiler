# Research: sources/linux/drivers/mfd/motorola-cpcap.c

## Purpose
This file is the SPI MFD core for Motorola CPCAP PMICs. It initializes a 16-bit regmap over SPI, verifies chip revision, sets up multiple regmap IRQ chips, and registers CPCAP child devices such as ADC, battery, charger, regulator, RTC, power button, USB PHY, LEDs, and codec.

## Important APIs and Data Structures
`struct cpcap_ddata` stores SPI, regmap, IRQ arrays, regmap config, and regmap IRQ chip data. `cpcap_irq_chip[]` defines three regmap IRQ chips: two private macro interrupt chips and one public bank covering interrupt registers 1 to 4. Exported `cpcap_sense_virq()` maps a Linux virq back to a CPCAP IRQ bit and reads the live sense register. `cpcap_mfd_devices[]` lists child cells with OF compatibles.

## Control Flow
`cpcap_probe()` configures SPI as 16-bit, mode 0, active-high chip select, initializes regmap, checks vendor/revision, initializes IRQ chips, disables DMA masks for children, and registers MFD devices. `cpcap_init_irq()` allocates the regmap IRQ array, initializes three IRQ chips over different ranges, and enables parent IRQ wake. Suspend disables the SPI IRQ; resume reenables it.

## Dependencies
The file depends on SPI, regmap, regmap-irq, CPCAP public MFD helpers for vendor/revision, and MFD core.

## Integration Points
Child drivers match the registered cell names and OF compatibles. IRQ consumers use regmap IRQ domains created by `devm_regmap_add_irq_chip()`. `cpcap_sense_virq()` is exported for child drivers that need to query live interrupt sense state.

## Risks
Revision check rejects devices older than revision 2.1, so older hardware is intentionally unsupported. `enable_irq_wake()` return value is ignored. Three IRQ chips share the same parent IRQ with `IRQF_SHARED`, so incorrect trigger configuration can affect all banks. Suspend disables the parent IRQ even though wake was enabled during init, which should be validated on target systems.

## Test and Build Signals
Build with SPI, regmap-irq, and CPCAP child drivers. Runtime signals include vendor/revision log, three IRQ domains registered, child devices created from OF nodes, and wake-capable IRQ behavior through suspend/resume.
