# Research: sources/linux/drivers/net/ethernet/xilinx/ll_temac.h

## Purpose
This header defines the LL TEMAC hardware register map, option bits, LocalLink DMA descriptor format, per-device state, access wrappers, and MDIO/core helper prototypes.

## Important APIs/Data Structures
- Packet constants: `XTE_HDR_SIZE`, `XTE_JUMBO_MTU`, and `XTE_MAX_JUMBO_FRAME_SIZE`.
- MAC options: `XTE_OPTION_*` and `XTE_OPTION_DEFAULTS`.
- LocalLink DMA registers and bits: `TX_*`, `RX_*`, `CHNL_CTRL_*`, `IRQ_*`, `CHNL_STS_*`, and `DMA_CONTROL_*`.
- TEMAC indirect/direct register offsets and masks for RX/TX config, flow control, speed, MDIO, MAC address, multicast, and interrupts.
- Descriptor/state: `struct cdmac_bd` and `struct temac_local`.
- Prototypes for indirect access and MDIO setup/teardown.

## Control Flow
The header itself does not execute, but it defines how `ll_temac_main.c` drives descriptor rings, DMA channels, indirect register access, MAC options, multicast tables, and MDIO.

## Dependencies
- Linux netdevice, OF, platform device, spinlock, and optional PowerPC DCR headers.
- Consumers must provide DMA, PHY, and platform context through `struct temac_local`.

## Integration Points
- Shared by `ll_temac_main.c` and `ll_temac_mdio.c`.
- `temac_ior()` and `temac_iow()` wrap endian-selected function pointers initialized during probe.
- `struct temac_local` stores PHY, MDIO, DMA, IRQ, descriptor, coalescing, checksum, and restart-work state used across the driver.

## Risks
- Register constants and descriptor layout are hardware ABI; wrong endian conversion or bit masks can break DMA or MAC control.
- The indirect access lock is a pointer and may be shared between TEMAC instances, so initialization/ownership must be correct.
- Several comments call out undocumented bits, indicating hardware behavior may rely on empirical knowledge.

## Test/Build Signals
- Compile coverage comes through the LL TEMAC composite object.
- Runtime signals include descriptor ring operation, indirect register access completion, MDIO transactions, multicast programming, and interrupt coalescing behavior.
