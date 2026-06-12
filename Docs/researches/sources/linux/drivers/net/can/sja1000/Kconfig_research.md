# Research: sources/linux/drivers/net/can/sja1000/Kconfig

## Purpose
This Kconfig file defines the SJA1000 CAN controller driver family and the bus/card-specific front ends that bind SJA1000 chips on PCI, PCMCIA, ISA, platform, and PC/104 hardware.

## Important APIs/data structures
- `menuconfig CAN_SJA1000` is the parent tristate for Philips/NXP SJA1000 devices and requires `HAS_IOMEM`.
- Child symbols select individual adapters: EMS PCI/PCMCIA, Fintek F81601, Kvaser PCI, PEAK PCI/PCMCIA/ExpressCard, PLX PCI bridge cards, ISA, platform, and TSCAN1.
- `CAN_PEAK_PCIEC` is a bool feature under `CAN_PEAK_PCI` and selects `I2C` and `I2C_ALGOBIT` for ExpressCard LED support.

## Control flow
There is no runtime control flow. Kernel configuration enables the common SJA1000 core and optional adapter drivers. Dependency clauses constrain each adapter to the bus or infrastructure it needs.

## Dependencies
The parent depends on MMIO support. PCI drivers depend on `PCI`; PCMCIA drivers depend on `PCMCIA`; PEAK PCMCIA also depends on `HAS_IOPORT_MAP`; TSCAN1 depends on ISA/PC104 or compile-test with IO ports.

## Integration points
The sibling Makefile consumes these symbols to build `sja1000.o` and the selected adapter objects. The adapter files then call common SJA1000 allocation, registration, interrupt, and cleanup APIs.

## Risks
Misconfigured dependencies can produce impossible builds, especially for PCMCIA IO mapping and PEAK ExpressCard I2C bit-banging. Because the child drivers rely on the common core, changes to `CAN_SJA1000` visibility affect many board-specific drivers.

## Test/build signals
Configuration tests should verify that each child symbol pulls in only valid bus dependencies and that `COMPILE_TEST` paths build on supported non-native architectures.
