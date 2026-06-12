# Research: sources/linux/drivers/net/usb/smsc75xx.c

## Purpose
`usbnet` mini-driver for SMSC LAN7500/LAN7505 USB 2.0 Gigabit Ethernet devices. It handles vendor register access, MDIO/EEPROM/dataport operations, MAC/PHY reset, checksum and segmentation offload setup, multicast filtering, WOL/suspend modes, and SMSC-specific RX/TX framing.

## Important APIs/Data Structures
- `struct smsc75xx_priv` stores the `usbnet` backpointer, receive-filter control word, WOL options, multicast hash table, dataport mutex, filter spinlock, deferred multicast work, and suspend flags.
- Register access helpers: `smsc75xx_read_reg`, `smsc75xx_write_reg`, and `_nopm` variants for suspend/resume paths.
- PHY helpers: `smsc75xx_mdio_read`, `smsc75xx_mdio_write`, `smsc75xx_phy_initialize`, `smsc75xx_link_reset`, and `smsc75xx_update_flowcontrol`.
- EEPROM and dataport helpers provide ethtool EEPROM access and multicast hash-table programming.
- Netdev/ethtool surfaces include MTU change, feature toggling, MII ioctl, WOL get/set, EEPROM get/set, and link-ksettings through `usbnet` MII helpers.

## Control Flow
- Bind discovers endpoints, allocates private state in `dev->data[0]`, initializes locks and deferred multicast work, enables default TX/RX checksum features, waits for device readiness, initializes the MAC address from device tree, EEPROM, or random fallback, then calls `smsc75xx_reset`.
- Reset waits for `PMT_CTL_DEV_RDY`, performs lite reset and PHY reset, writes the MAC address, programs burst capacity and bulk-in delay according to speed and `turbo_mode`, sets FIFO sizes, clears interrupts, applies default LED/GPIO behavior if EEPROM is absent, configures flow/filter/checksum state, initializes the PHY, enables interrupt endpoint PHY events, enables MAC auto speed/duplex detection, starts TX/RX MAC and FIFO paths, and sets max RX frame length.
- Multicast changes update `pdata->rfe_ctl` and a 512-bit hash table under a spinlock, then defer dataport and register writes to workqueue context.
- Interrupt status packets are four-byte words; PHY interrupt bits defer `EVENT_LINK_RESET`, which clears interrupt status, checks MII media, reads local/remote pause advertisement, and updates flow-control registers.
- RX fixup consumes two SMSC RX command words plus padding, validates length and error bits, updates RX error counters, strips FCS, applies RX checksum completion, splits multi-frame aggregates, and returns frames through `usbnet`.
- TX fixup reserves eight bytes, emits command words with length/FCS, partial-checksum flags, and LSO MSS when applicable.
- Suspend selects SUSPEND1/2/3 for autosuspend or configures WOL filters and SUSPEND0 for system sleep. Resume clears wake sources, powers PHY up after SUSPEND2, waits for readiness, and resumes `usbnet`.

## Dependencies
- Header constants from `smsc75xx.h` define all register offsets and bit masks.
- `usbnet` provides bulk transfer lifecycle, MII ioctl helpers, event deferral, suspend/resume scaffolding, and USB driver probe/disconnect.
- Linux MII, ethtool, CRC16/CRC32, bit-reversal, device-tree MAC, and wakeup APIs.
- USB vendor requests `USB_VENDOR_REQUEST_READ_REGISTER` and `USB_VENDOR_REQUEST_WRITE_REGISTER`.

## Integration Points
- Registered as USB driver `smsc75xx` for SMSC vendor ID `0x0424` products `0x7500` and `0x7505`.
- Integrates with netdev feature negotiation through `ndo_set_features`, hardware checksum flags, and `NETIF_F_IP_CSUM`, `NETIF_F_IPV6_CSUM`, `NETIF_F_RXCSUM`.
- Uses `usbnet` `driver_info` callbacks for bind, unbind, reset, link reset, RX/TX fixups, status, and power management.
- Exposes WOL and EEPROM controls via ethtool and MII access via `ndo_eth_ioctl`.

## Risks
- Reset programming is long and ordered; a missed error check or register ordering change can leave MAC, FIFO, PHY, or offload engines half-enabled.
- Multicast programming splits state update and hardware writes across spinlock and workqueue, so races with feature changes or teardown need careful handling.
- Suspend code has many WOL branches and `_nopm` accesses; using normal PM-aware USB calls in those paths could deadlock or resume the device unexpectedly.
- RX aggregate parsing trusts command-word lengths enough to mutate shared SKBs; bad device data must keep returning failure without over-pulling.
- The inspected corpus contains a few duplicated tokens/lines around some functions, which should be treated as build-risk signals for this subset.

## Test/Build Signals
- Build signal: requires `smsc75xx.h` constants and `usbnet` APIs; successful compile validates netdev, ethtool, and PM callback signatures.
- Probe/reset signal: logs around readiness, lite reset, PHY reset, burst size, FIFO sizes, ID revision, and RFE control indicate initialization progress.
- Runtime signal: PHY interrupts should produce `EVENT_LINK_RESET`; flow control should follow negotiated MII pause capabilities.
- Data-path signal: RX checksum offload should mark `CHECKSUM_COMPLETE`, TX partial checksum/LSO should set command-word bits, and malformed RX commands should increment RX errors or drops.
