# Research: sources/linux/arch/mips/bcm47xx/Kconfig

## Purpose
This Kconfig file separates BCM47xx support into SSB-based older boards and BCMA-based newer boards, selecting the bus, CPU, GPIO, and PCI capabilities each class requires.

## Important APIs/Data Structures
- `BCM47XX_SSB` selects legacy Sonics Silicon Backplane support and related SSB host, GPIO, and PCI bridge options.
- `BCM47XX_BCMA` selects newer BCMA support, MIPS32r2/highmem capability, VI IRQ support, and BCMA GPIO/PCI drivers.

## Control Flow
No runtime flow. Configuration determines which backplane framework and CPU capability set the BCM47xx build targets.

## Dependencies
- Parent `BCM47XX` symbol.
- Optional `PCI` gating for SSB/BCMA PCI host selections.

## Integration Points
These symbols influence the entire BCM47xx architecture stack by determining which backplane framework provides low-level services.

## Risks
- Enabling both paths broadens support but also broadens the tested matrix and image size.
- The selected CPU capability differs between SSB and BCMA systems, so incorrect configuration can create subtle runtime breakage.

## Test/Build Signals
- Correct symbol selection and successful builds for both SSB and BCMA targets are the key checks.
