# Research: sources/linux/drivers/net/ethernet/ti/tlan.h

## Purpose
This header defines the hardware constants, descriptor layouts, private driver state, and inline I/O helpers for the TI ThunderLAN Ethernet driver implemented in `tlan.c`.

## Important APIs/Data Structures
- `struct tlan_buffer` and `struct tlan_list` describe ThunderLAN DMA list descriptors. Each list has a forward pointer, completion/status flags, frame size, and up to `TLAN_BUFFERS_PER_LIST` buffer descriptors.
- `struct tlan_priv` is the per-netdev private state: PCI/netdev pointers, coherent DMA storage, RX/TX descriptor rings and DMA addresses, ring indices, PHY state, timers, adapter metadata, speed/duplex/AUI settings, lock, and reset work item.
- Frame, ring, and module limits include `TLAN_MIN_FRAME_SIZE`, `TLAN_MAX_FRAME_SIZE`, `TLAN_NUM_RX_LISTS`, `TLAN_NUM_TX_LISTS`, `MAX_TLAN_BOARDS`, and `TX_TIMEOUT`.
- Adapter flags such as `TLAN_ADAPTER_UNMANAGED_PHY`, `TLAN_ADAPTER_BIT_RATE_PHY`, `TLAN_ADAPTER_USE_INTERN_10`, and `TLAN_ADAPTER_ACTIVITY_LED` describe board-specific behavior consumed by `tlan.c`.
- Register and bit macros define EISA IDs, host command/status registers, internal DIO registers, interrupt codes, MII/PHY registers, and ThunderLAN-specific PHY fields.
- Inline helpers `tlan_dio_read8/16/32()`, `tlan_dio_write8/16/32()`, `tlan_clear_bit()`, `tlan_get_bit()`, `tlan_set_bit()`, and `tlan_hash_func()` implement internal register access and multicast hash generation.

## Control Flow
There is no standalone runtime flow in this header. It shapes `tlan.c` by providing descriptor formats, register offsets, bit definitions, timer state IDs, and inline helpers used during probe, open, interrupt handling, reset, PHY management, multicast programming, and EEPROM/MII bit-banging.

## Dependencies
- Includes Linux I/O, type, and network device headers: `<linux/io.h>`, `<linux/types.h>`, and `<linux/netdevice.h>`.
- Expects the C file to provide the global `debug` variable used by `TLAN_DBG`.
- Register access helpers depend on legacy port-I/O primitives such as `outw()`, `inb()`, `inw()`, and `inl()`.

## Integration Points
- `tlan.c` uses `struct tlan_priv` as `netdev_priv()` storage and fills the descriptor rings described here.
- MII and EEPROM routines use the `TLAN_NET_SIO` bit definitions plus `tlan_set_bit()`/`tlan_clear_bit()` for serial bus bit-banging.
- Multicast receive filtering uses `tlan_hash_func()` to map multicast addresses into the two hardware hash registers.
- The PCI/EISA probe paths use device IDs, EISA offsets, adapter flags, and speed/duplex constants from this header.

## Risks
- The descriptor and register definitions are tightly coupled to ThunderLAN hardware layout; size or offset changes would break DMA and MMIO/PIO interactions.
- `TLAN_MAX_FRAME_SIZE` is 1600 while the driver uses `NETCP_MAX_FRAME_SIZE` elsewhere only in unrelated files; changes to MTU assumptions must be local to ThunderLAN.
- `TLAN_DBG` depends on a file-scope `debug` symbol and emits via `printk`, so careless reuse outside `tlan.c` would not be self-contained.
- `tlan_dio_write32()` writes to `TLAN_DIO_DATA + (internal_addr & 0x2)`, mirroring existing hardware access behavior; generic refactoring could accidentally change alignment semantics.

## Test/Build Signals
- Successful compilation of `tlan.c` is the primary build signal because this header is not used independently.
- Runtime signals include valid descriptor-ring operation, correct multicast filtering, MII register reads/writes through ioctl, and EEPROM MAC reads during initialization.
- Debug builds with `debug` masks exercise `TLAN_DBG`, DIO register dumps, PHY dumps, and descriptor-list printing paths.
