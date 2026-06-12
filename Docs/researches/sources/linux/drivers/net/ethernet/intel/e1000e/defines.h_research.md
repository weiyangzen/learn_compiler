# Research: sources/linux/drivers/net/ethernet/intel/e1000e/defines.h

## Purpose
`defines.h` is the shared constant catalog for the e1000e driver. It names register bit fields, descriptor controls, interrupt causes, flow-control encodings, NVM layout values, LED encodings, PCI/PHY constants, and PHY register masks used across the hardware-family and generic helper files.

## Important APIs/Data Structures
- MAC control/status masks cover CTRL, STATUS, RCTL, TCTL, TXDCTL, RFCTL, RXCW/TXCW, GCR/GCR2, EECD, MDIC, and many other device registers.
- Descriptor and packet-processing constants define receive control, transmit descriptor behavior, VLAN filter sizing, checksum/timestamp bits, and DMA/no-snoop settings.
- NVM constants define word offsets such as `NVM_INIT_CONTROL2_REG`, `NVM_ID_LED_SETTINGS`, `NVM_CHECKSUM_REG`, checksum target `NVM_SUM`, SPI opcodes, polling flags, and flash update limits.
- LED constants encode default/forced LED behavior across ID LED fields.
- PHY constants include PHY IDs for supported parts, MII register masks, Marvell M88, IGP, BM, GG82563, and MDIC access fields.

## Control Flow
The header has no executable flow, but it shapes control decisions in the driver. For example, `82571.c` uses EECD and NVM constants to choose flash vs SPI EEPROM behavior, RXCW/TXCW bits to drive SerDes state transitions, and RFCTL/GCR bits for hardware errata. `ethtool.c` uses register masks to validate register tests, loopback setup, WoL flags, RSS fields, EEE state, and timestamp capabilities.

## Dependencies
`defines.h` is included by `hw.h`, which makes these constants available to most e1000e code through `e1000.h`. It depends on standard kernel bit helpers such as `BIT()` being available through the broader include chain in consumers. Some macros combine with register offsets from `regs.h` and structure/function contracts from `hw.h`.

## Integration Points
This file is a cross-module integration contract: chip-specific files, generic MAC/PHY/NVM code, netdev logic, ethtool handlers, and PTP support all use the same symbolic names for hardware bits. It allows operation tables in `82571.c` and ethtool diagnostics in `ethtool.c` to program the same hardware without duplicating magic values.

## Risks
The largest risk is silent hardware misprogramming: a wrong mask, shift, or offset-like value can compile cleanly while breaking reset, link, NVM updates, interrupts, checksum offload, timestamping, or power management. Some constants encode hardware errata workarounds, so apparently unused or obscure bits can still be required for stability. NVM constants are especially sensitive because writes can persist across reboots.

## Test/Build Signals
Build signals are broad because most driver objects include this header. Runtime validation includes successful probe, link negotiation, EEPROM checksum validation, ethtool register and EEPROM tests, interrupt tests, WoL behavior, RSS field reporting, EEE reporting, and timestamp configuration. Regressions often surface as Tx timeouts, PHY access errors, bad NVM checksums, or ethtool diagnostic failures rather than direct compile errors.
