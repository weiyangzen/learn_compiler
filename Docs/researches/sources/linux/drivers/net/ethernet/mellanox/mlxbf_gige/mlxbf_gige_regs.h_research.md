# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_regs.h

## Purpose
`mlxbf_gige_regs.h` defines the MMIO register map and bit fields for the BlueField Gigabit Ethernet block, including core status/control, interrupts, RX/TX queue programming, MAC filtering, RX DMA, MAC configuration, PLU/LLU link registers, pause counters, and hardware-version-dependent offsets.

## Important APIs And Data Structures
- Version constants distinguish BF2 and BF3 hardware.
- Interrupt status/enable/mask bits define RX, MAC/TRN, software, TX, and hardware error conditions.
- Queue registers define RX WQE/CQE bases, TX WQ base, queue size logs, producer/consumer indexes, and TX completion address.
- MAC filter registers and bits configure broadcast/local filters, multicast, promiscuous range, pass/discard counters, and CRC stripping.
- PLU/LLU constants define SGMII modes, IPG sizes, pause counter offsets, and LLU counter-enable bits.

## Control Flow
The header is not executable. Driver source files use these offsets and masks to program hardware during probe/open, RX/TX init, interrupt handling, ethtool dumps, PHY link adjustment, and port cleanup.

## Dependencies
- `linux/bitfield.h` for masks and field extraction/preparation.
- The private driver state supplies `priv->base`, `priv->llu_base`, `priv->plu_base`, and `priv->hw_version` used with these offsets.
- BF2/BF3 behavior in main, ethtool, and MDIO depends on the version constants here.

## Integration Points
- `mlxbf_gige_main.c` reads version/status/control and configures MAC/link behavior.
- `mlxbf_gige_rx.c` and `mlxbf_gige_tx.c` program queue bases and indexes.
- `mlxbf_gige_intr.c` uses interrupt bits for handling and clearing events.
- `mlxbf_gige_ethtool.c` uses register size and pause-counter offsets for user diagnostics.

## Risks
- Incorrect offsets or masks cause direct hardware misprogramming.
- BF2/BF3 conditional macros can silently read the wrong pause or LLU register if `hw_version` is wrong.
- Register side effects such as write-one-to-clear interrupt status require callers to use masks carefully.
- Queue-size reset values and log fields must match hardware-supported ring sizes.

## Test/Build Signals
- Build coverage comes from all driver C files including this header.
- Runtime signals include correct hardware version detection, successful queue setup, working interrupts, ethtool register dumps, and link-mode changes.
- Hardware bring-up should validate each register block on BF2 and BF3 devices.
