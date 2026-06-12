# Research: sources/linux/arch/mips/bcm63xx/Kconfig

## Purpose
Declares build-time configuration symbols for this MIPS platform subtree, notably `BCM63XX_CPU_3368`, `BCM63XX_CPU_6328`, `BCM63XX_CPU_6338`, `BCM63XX_CPU_6345`, `BCM63XX_CPU_6348`, `BCM63XX_CPU_6358`, `BCM63XX_CPU_6362`, `BCM63XX_CPU_6368`.

## Important APIs/Data Structures
- Config symbols: `BCM63XX_CPU_3368`, `BCM63XX_CPU_6328`, `BCM63XX_CPU_6338`, `BCM63XX_CPU_6345`, `BCM63XX_CPU_6348`, `BCM63XX_CPU_6358`, `BCM63XX_CPU_6362`, `BCM63XX_CPU_6368`

## Control Flow
Control flow is build-time only: the file declares symbols `BCM63XX_CPU_3368`, `BCM63XX_CPU_6328`, `BCM63XX_CPU_6338`, `BCM63XX_CPU_6345`, `BCM63XX_CPU_6348`, `BCM63XX_CPU_6358`, `BCM63XX_CPU_6362`, `BCM63XX_CPU_6368`; pulls dependent symbols such as `SYS_HAS_CPU_BMIPS4350`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS4350`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS32_3300`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS32_3300`, `SYS_HAS_CPU_BMIPS32_3300`.

## Dependencies
- Selected Kconfig dependencies: `SYS_HAS_CPU_BMIPS4350`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS4350`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS32_3300`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS32_3300`, `SYS_HAS_CPU_BMIPS32_3300`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS4350`, `HAVE_PCI`, `SYS_HAS_CPU_BMIPS4350`

## Integration Points
Feeds symbol selection for sibling source files rather than runtime call chains.

## Risks
- Wrong symbol selection can build an image with mismatched CPU, board, or feature assumptions that only fail at boot.

## Test/Build Signals
- Build signal: enabling the declared symbols changes object coverage or CPU/board capability selection during configuration.
