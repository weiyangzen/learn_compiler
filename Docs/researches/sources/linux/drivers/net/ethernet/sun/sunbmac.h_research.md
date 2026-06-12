# Research: sources/linux/drivers/net/ethernet/sun/sunbmac.h

## Purpose

`sunbmac.h` defines the register map, descriptor formats, ring constants, transceiver constants, and private driver state for the Sun BigMAC 100baseT Ethernet driver. It is paired with `sunbmac.c`, which uses these definitions to program QEC global registers, the QEC BigMAC channel, the BigMAC core, and the BigMAC transceiver PAL/MDIO interface.

## Important APIs and Data Structures

- QEC global register offsets (`GLOB_CTRL`, `GLOB_STAT`, `GLOB_PSIZE`, `GLOB_MSIZE`, `GLOB_RSIZE`, `GLOB_TSIZE`) and bits define global reset, BigMAC mode, burst size, parity, packet size, and interrupt status.
- QEC channel register offsets (`CREG_CTRL`, `CREG_STAT`, `CREG_RXDS`, `CREG_TXDS`, masks, FIFO pointers, collision counter) define per-BigMAC DMA and interrupt control.
- BigMAC core register offsets (`BMAC_*`) cover XIF config, status/mask, TX/RX reset/config, packet sizing, counters, MAC address registers, hash filters, address filters, and state machine diagnostics.
- `BIGMAC_*` masks define the status, interrupt, TX config, RX config, XIF, and filtering semantics used during initialization, interrupt handling, multicast programming, and stats collection.
- Transceiver register and bit definitions (`TCVR_TPAL`, `TCVR_MPAL`, `FRAME_READ`, `FRAME_WRITE`, `MGMT_PAL_*`, `TCVR_PAL_*`) define the bit-banged management interface used by `sunbmac.c`.
- `struct be_rxd` and `struct be_txd` are the hardware RX/TX descriptors. `RXD_OWN`, `RXD_LENGTH`, `TXD_OWN`, `TXD_SOP`, `TXD_EOP`, and `TXD_LENGTH` encode ownership, boundaries, and packet length.
- Ring constants fix both RX and TX rings at 256 entries, with wrap helpers `NEXT_RX`, `NEXT_TX`, `PREV_RX`, and `PREV_TX`.
- `TX_BUFFS_AVAIL(bp)` computes available TX ring slots from `tx_old` and `tx_new`, leaving one slot empty to distinguish full from empty.
- `struct bmac_init_block` is the coherent DMA block containing all RX and TX descriptors.
- `enum bigmac_transceiver` records internal/external/no transceiver detection. `enum bigmac_timer_state` controls the forced link-mode retry timer.
- `struct bigmac` is the private netdevice state: mapped QEC/BigMAC/transceiver registers, coherent descriptor block and DMA address, spinlock, RX/TX skb arrays and indexes, board revision, transceiver type, burst capabilities, PHY register shadows, timer state, platform-device backpointers, and the `net_device`.
- `big_mac_alloc_skb()` allocates RX buffers with extra space and reserves bytes so DMA data starts on a 64-byte aligned address.

## Control Flow

The header has only an allocation helper and macros, but it directly shapes `sunbmac.c` control flow:

1. Probe maps register windows sized by `GLOB_REG_SIZE`, `CREG_REG_SIZE`, `BMAC_REG_SIZE`, and `TCVR_REG_SIZE`, allocates `struct bmac_init_block`, and stores all state in `struct bigmac`.
2. Hardware initialization uses QEC and BigMAC register constants to reset global/channel/core units, program descriptor DMA addresses, program FIFO partition pointers, install the MAC address, clear hash tables, set interrupt masks, and enable TX/RX.
3. RX/TX paths consume and produce `struct be_rxd`/`struct be_txd` entries using ownership bits and ring wrap macros.
4. Link setup uses the transceiver constants and `enum bigmac_transceiver` to bit-bang MII register reads/writes, detect internal vs external PHY, and retry forced 100baseT then 10baseT modes through the timer state machine.
5. Multicast mode programming writes the hash table registers and toggles `BIGMAC_RXCFG_PMISC`/`BIGMAC_RXCFG_HENABLE` based on netdevice flags.

## Dependencies

This header assumes Linux Ethernet and driver types are already available to the C file: fixed-width integer types, `struct sk_buff`, `struct net_device`, `struct platform_device`, `struct timer_list`, `spinlock_t`, `dma_addr_t`, `gfp_t`, and constants such as `ETH_FRAME_LEN`. It also depends on SBUS-style register access and DMA semantics in `sunbmac.c`.

## Integration Points

- `sunbmac.c` includes this header and is the only file in the listed subset that consumes the definitions.
- Netdevice integration is through `struct bigmac`, `struct net_device`, RX/TX skb arrays, stats updates, ethtool ops, and netdev ops.
- Platform/SBUS integration is represented by QEC and BigMAC `platform_device` pointers and register resource sizes.
- DMA integration is through the coherent `struct bmac_init_block`, descriptor DMA addresses, and streaming DMA maps attached to each skb.
- PHY/link integration is via the transceiver PAL management constants and software PHY register shadows.

## Risks

- Hardware programming is register-order sensitive. The constants here are low-level and do not protect callers from writing registers while RX/TX is active.
- `TX_BUFFS_AVAIL()` relies on ring indexes being updated under the driver lock and on the ring size being a power of two.
- RX descriptors expose only an 11-bit length field, and buffer sizes must remain compatible with `RXD_LENGTH`.
- `big_mac_alloc_skb()` aligns the DMA start by reserving space; changing RX buffer sizing or reserve order in the C file could break alignment or usable length.
- The header encodes BigMAC/QEC hardware assumptions from older SBUS systems; portability depends on keeping accessors, endian handling, and DMA addresses consistent with that bus.

## Test and Build Signals

- Compilation of `sunbmac.c` is the primary build signal for this header.
- Runtime probe should successfully map all four register regions, reset QEC, allocate the descriptor block, and register a netdevice.
- Open/close smoke tests should initialize rings, start link timer negotiation, request/free IRQs, and clean descriptors without leaked skbs.
- Packet tests should exercise descriptor ownership transitions, TX completion reclamation, RX copy vs buffer-swap paths, multicast hash programming, and stats counter reads.
