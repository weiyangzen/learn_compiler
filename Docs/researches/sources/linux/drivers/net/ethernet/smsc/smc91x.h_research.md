# Research: sources/linux/drivers/net/ethernet/smsc/smc91x.h

## Purpose
This header is the hardware abstraction and register map for the legacy SMSC SMC91x/LAN91Cxx Ethernet driver family. It centralizes architecture-specific I/O access methods, private driver state, register offsets, bit definitions, PHY constants, and packet FIFO helper macros used by the corresponding C driver.

## Important APIs/Data Structures
- `struct smc_local` is the core per-device state container: pending TX skb, tasklet, power/reset GPIOs, chip version, current TX/RX/PHY modes, MII state, work item, netdev pointer, spinlock, optional PXA DMA state, mapped register bases, bus shift, alignment workaround flag, and copied `smc91x_platdata`.
- `SMC_8BIT()`, `SMC_16BIT()`, and `SMC_32BIT()` select the active data-bus width from platform flags.
- Architecture blocks define `SMC_inb/inw/inl`, `SMC_outb/outw/outl`, and FIFO burst helpers for ARM, Atari, ColdFire, and default MMIO platforms.
- Register macros cover the banked SMC91x register space: `TCR_REG`, `RCR_REG`, `CONFIG_REG`, `MMU_CMD_REG`, `PN_REG`, `PTR_REG`, `DATA_REG`, `INT_REG`, `MCAST_REG*`, `MII_REG`, `REV_REG`, and related status/control bits.
- Packet helpers such as `SMC_GET_PKT_HDR`, `SMC_PUT_PKT_HDR`, `SMC_PUSH_DATA`, and `SMC_PULL_DATA` hide bus-width, alignment, and optional DATACS details for TX/RX payload movement.

## Control Flow
The header itself has no standalone runtime entry point, but it shapes the driver's flow. The driver selects a register bank with `SMC_SELECT_BANK()`, uses bank-specific accessors to configure MAC/PHY/MMU registers, allocates or releases packet memory with `MMU_CMD_REG`, and moves packet data through `DATA_REG` using the width-aware push/pull macros. Interrupt handling reads `INT_REG`, acknowledges bits with `SMC_ACK_INT()`, and updates `IM_REG` through `SMC_SET_INT_MASK()`.

On PXA builds, receive FIFO reads can be redirected through DMA helper paths. Those helpers map the destination buffer, configure a DMA slave transfer from the device physical address, poll for completion or error, terminate the channel, and unmap the buffer. If no DMA channel is available, they fall back to CPU `readsw/readsl`.

## Dependencies
- Linux networking and DMA infrastructure: `sk_buff`, `net_device`, `mii_if_info`, `work_struct`, tasklets, GPIO descriptors, DMA engine, and DMA mapping on PXA.
- Platform configuration from `<linux/smc91x.h>`.
- Architecture-specific I/O primitives such as `readb/readw/readl`, `ioread*`, `readsw/readsl`, and ColdFire big-endian accessors.

## Integration Points
- Included by the SMC91x driver implementation to provide all low-level chip access.
- Integrates with platform data through `struct smc91x_platdata`, including bus width flags, I/O shift, and platform-specific workarounds.
- Integrates with the PHY/MII layer through PHY register constants and `struct mii_if_info`.
- Optional PXA DMA integration depends on the driver filling `physaddr`, `device`, and `dma_chan` in `struct smc_local`.

## Risks
- The register model is banked; using a register macro without selecting the correct bank risks programming the wrong hardware register. The debug `SMC_REG()` path can catch this only when enabled.
- Bus-width and alignment workarounds are highly platform-sensitive. A wrong `SMC91X_USE_*` flag, I/O shift, or PXA halfword alignment setting can cause corrupted register or FIFO accesses.
- The packet push/pull helpers rely on call-site variables such as `ioaddr`, `lp`, and sometimes `dev`, making macro misuse harder to catch at compile time.
- DMA receive helpers poll synchronously in interrupt context and must preserve buffer alignment and DMA mapping correctness.

## Test/Build Signals
- Build signals vary by architecture: ARM, Atari, ColdFire, and generic MMIO select different macro bodies and may expose different compile failures.
- Runtime bring-up signals include successful chip revision detection through `REV_REG`, valid MAC address reads from `ADDR*_REG`, working interrupt mask/ack behavior, and RX/TX packet movement through `DATA_REG`.
- DMA-specific validation requires PXA builds with an available DMA channel and packet receive traffic that exercises `SMC_insw` or `SMC_insl`.
