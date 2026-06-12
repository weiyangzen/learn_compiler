# Research: sources/linux/drivers/net/ethernet/xircom/xirc2ps_cs.c

## Purpose
This file implements the legacy Xircom 16-bit PCMCIA Ethernet driver for CreditCard Ethernet, RealPort, and several Ethernet/modem combo cards. It probes PCMCIA CIS tuples, configures I/O windows and IRQs, identifies card variants, performs register-level reset and media selection, implements a netdev data path using port I/O, and supports basic ethtool and MII ioctls on Mohawk-style cards.

## Important APIs and Data Structures
- `struct local_info` is the per-device private state: card type, PCMCIA device, variant flags (`mohawk`, `dingo`, `modem`, `new_mii`), optional Dingo CCR mapping, manufacturer string, Tx timeout work, and last Tx pointer.
- Register macros and enums define the Xircom command/status pages, MAC registers, MII GPIO bits, and card type constants.
- Module parameters `if_port`, `full_duplex`, `do_sound`, and `lockup_hack` alter media forcing, duplex, speaker enable, and interrupt loop behavior.
- `netdev_ops` maps Linux netdev methods to `do_open()`, `do_stop()`, `do_start_xmit()`, `xirc_tx_timeout()`, `do_config()`, `do_ioctl()`, multicast setup, and standard MAC address validation.
- `xirc2ps_cs_driver` is the PCMCIA driver with probe, remove, suspend, resume, and device ID table.

## Control Flow
`xirc2ps_probe()` allocates the netdev, initializes PCMCIA config defaults and netdev operations, then calls `xirc2ps_config()`. Configuration validates manufacturer and card type from CIS data, retrieves the MAC address from several tuple formats, requests suitable I/O ranges and IRQs, handles special modem/Dingo resource mapping, chooses the initial media port, registers the netdev, and logs hardware details. `do_open()` verifies card presence, increments the PCMCIA open count, starts the queue, and calls `do_reset()`. Reset powers the card, soft-resets the MAC, selects media or initializes MII, writes MAC/multicast filters, configures interrupts and LEDs, and puts the MAC online. Transmit writes frame length/data through the Ethernet data port and starts transmission on Mohawk cards. The ISR disables/re-enables interrupts around a loop that drains received packets, updates Rx/Tx stats, handles errors and overruns, wakes the queue on Tx completion, and dynamically tunes the maximum receive work per interrupt. Stop disables interrupts and powers the card down.

## Dependencies
The driver depends on PCMCIA core APIs, CIS tuple parsing, I/O-port accessors, netdev/etherdevice/skb APIs, MII ioctl definitions, workqueues, timers/jiffies, and architecture I/O support. Kconfig requires `PCMCIA` and `HAS_IOPORT`. It also uses manufacturer constants from PCMCIA headers plus local fallbacks for Compaq IDs.

## Integration Points
The PCMCIA ID table matches Xircom, Compaq, Intel, Toshiba, and related cards. The netdev is registered against the PCMCIA device and removed during card detach. The bit-banged MII helpers back `SIOCGMIIPHY`, `SIOCGMIIREG`, and `SIOCSMIIREG` for supported Mohawk cards. Suspend/resume call powerdown/reset when the card is open. Module and boot parameters provide legacy configuration paths for media and duplex.

## Risks
This is old hardware code with many variant-specific paths and timing delays. Card insertion/removal races are handled partly by PCMCIA presence checks and `0xff` register reads, but interrupt and detach paths remain sensitive. The ISR can process substantial receive data and has a `lockup_hack` loop, so latency and livelock behavior need care. The Tx path stops the queue before verifying space and returns `NETDEV_TX_BUSY` on insufficient FIFO space. Dingo combo-card attribute-memory mapping and CCR writes are fragile and must match PCMCIA resource setup. MII is bit-banged with microsecond delays and variant-specific register paging.

## Test and Build Signals
Build is controlled by `CONFIG_PCMCIA_XIRC2PS` and requires PCMCIA plus I/O-port support. Runtime signals include CIS/card-type logs, MAC address discovery, port/IRQ registration, media selection, MII detection, Tx timeout notices, and interrupt debug output when enabled. Testing should cover module parameters, supported and unsupported CIS tuples, insert/remove, suspend/resume, forced media ports, 10/100 MII negotiation, traffic with multicast/promiscuous modes, Tx timeout recovery, and combo-card resource handling.
