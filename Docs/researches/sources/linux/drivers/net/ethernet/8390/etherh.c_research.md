# Research: sources/linux/drivers/net/ethernet/8390/etherh.c

## Purpose

`etherh.c` supports Acorn expansion-card EtherH and EtherM NS8390-based Ethernet adapters. It supplies card-specific register offsets, DMA dataport access, media-selection logic, MAC address discovery, and expansion-card probe/remove glue around the generic 8390 core.

## Important APIs and Data Structures

- `struct etherh_priv` stores mapped IOC/MEMC pointers, DMA base, product id, control port state, and ethtool-supported media flags.
- `struct etherh_data` describes one supported card variant: NS8390 register offset, dataport offset, control port offset, whether control lives in IOC space, user-visible name, supported media, TX start page, and stop page.
- `etherh_netdev_ops` uses local open/close/configuration callbacks plus lib8390 transmit, timeout, stats, multicast, MAC validation, and optional poll-controller operations.
- `etherh_ethtool_ops` exposes driver info, timestamp info, message level, and legacy 10 Mb half-duplex media settings.
- `etherh_ops` implements expansion-card IRQ enable/disable by manipulating the board control port.
- Static variant descriptors (`etherm_data`, `etherlan500_data`, `etherlan600_data`, `etherlan600a_data`) map `ecard_id` matches to board layouts.

## Control Flow

`etherh_init()` initializes two register-offset tables, then registers an expansion-card driver. `etherh_probe()` requests card resources, allocates an 8390 netdev with `etherh_priv`, assigns netdev and ethtool operations, maps MEMC space and optionally IOCFAST space, computes `base_addr`, `dma_base`, and `ctrl_port`, installs expansion-card IRQ operations for non-NIC slots, reads or synthesizes the MAC address, fills `ei_local` callbacks and buffer page layout, resets and initializes the 8390 stopped, registers the netdev, and stores driver data on the expansion card.

Open requests the IRQ, performs media selection. If automedia is enabled, it tries 10baseT first, checks link/heartbeat state, and falls back to 10base2. It then resets and opens the generic 8390 core. Close shuts down the core and frees the IRQ. `etherh_set_config()` and ethtool link settings allow users to switch between BNC and twisted-pair modes when supported.

Packet I/O goes through `etherh_get_header()`, `etherh_block_input()`, and `etherh_block_output()`. These program remote DMA registers through the 8390 register window but move bytes or words through `etherh_priv(dev)->dma_base`; transmit waits for `ENISR_RDC` and resets/reinitializes on timeout.

## Dependencies

The file includes expansion-card APIs from `<asm/ecard.h>`, Acorn system serial information, MMIO helpers, netdevice/etherdevice/ethtool APIs, delays, jiffies, and `lib8390.c`. The included 8390 core consumes the local `ei_inb`/`ei_outb` and `EI_SHIFT` definitions. It depends on expansion-card chunk/resource parsing for MAC addresses and card IDs.

## Integration Points

- `ecard_register_driver()` binds IDs in `etherh_ids` to `etherh_probe()`.
- The generic 8390 core handles transmit, receive, stats, multicast, and interrupt processing after this file supplies reset and block transfer callbacks.
- Expansion-card IRQ masking routes through `ecard_setirq()` and `etherh_ops`.
- User-visible media control is exposed through `ndo_set_config` and ethtool link settings.

## Risks

- The driver trusts variant layout descriptors and manually computes MMIO offsets; an incorrect product match can make register and dataport accesses hit the wrong region.
- `etherm_addr()` can fail if system serial data is absent, and `etherh_probe()` does not visibly check the return before installing the MAC buffer.
- Media detection relies on product-specific control/status bits and a short delay, so link state can be misdetected on marginal hardware.
- Remote-DMA transfer functions only log and return on `dmaing` conflicts, which would corrupt or drop packets if locking assumptions break.
- Several duplicated lines appear in the source, including repeated conditions in MAC parsing and repeated assignments; they are maintenance signals even when semantically harmless.

## Test and Build Signals

Build coverage requires the Acorn expansion-card environment and the EtherH/EtherM configuration. Probe success should show resource request success, MMIO mappings, a valid MAC address, stopped 8390 initialization, and `register_netdev()` success. Runtime signals include open/close IRQ lifecycle, successful automedia fallback, ethtool port switching, RX/TX through byte and word dataport paths, multicast filter updates from lib8390, and Tx RDC timeout recovery.
