# Research: sources/linux/drivers/net/ethernet/8390/hydra.c

## Purpose

`hydra.c` is the Zorro-II driver for Hydra Systems Amiganet boards. These boards expose an NS8390-compatible NIC with onboard RAM; this file maps that board into the generic 8390 core with Amiga/Zorro-specific address conversion, MAC PROM reads, shared-memory packet copies, and a shared Amiga ports IRQ.

## Important APIs and Data Structures

- `hydra_zorro_tbl` matches `ZORRO_PROD_HYDRA_SYSTEMS_AMIGANET`.
- `hydra_driver` binds Zorro probe/remove callbacks.
- `hydra_netdev_ops` provides local open/close and uses lib8390 for transmit, timeout, stats, multicast, MAC validation, MAC setting, and optional poll-controller behavior.
- A static `hydra_offsets[16]` register-offset table maps 8390 registers to even byte offsets.
- `hydra_get_8390_hdr()`, `hydra_block_input()`, and `hydra_block_output()` implement the 8390 memory callbacks using direct Zorro memory copies and word swaps.

## Control Flow

Module init registers a Zorro driver. `hydra_init_one()` reserves the board memory window and delegates to `hydra_init()`. `hydra_init()` computes the Zorro virtual board base, NIC base, and MAC PROM address, allocates an 8390 netdev, reads the MAC bytes from the address PROM, programs word mode, assigns `base_addr` and the Amiga ports IRQ, requests the shared IRQ, fills the `ei_status`/`ei_local` 8390 fields, initializes the core stopped, registers the netdev, and stores it as Zorro driver data.

Open just calls `__ei_open()` because the IRQ was requested during probe. Close logs the shutdown and calls `__ei_close()`. Remove unregisters the netdev, frees the shared IRQ, releases the reserved Zorro memory region, and frees the netdev.

Packet input/output is shared-memory based. RX headers are read from board RAM, word-swapped, and presented to the 8390 core. RX packet data wraps around the ring if the transfer crosses the stop page. TX copies the packet into board RAM at the requested start page, rounding odd byte counts up to an even count.

## Dependencies

The file includes Zorro bus APIs, Amiga IRQ/hardware definitions, low-level Amiga I/O helpers (`z_readw`, `z_memcpy_fromio`, `z_memcpy_toio`), netdevice/etherdevice APIs, and `lib8390.c`. The generic core is included directly after local `ei_inb`/`ei_outb` macros and `EI_SHIFT` are defined.

## Integration Points

- Zorro matching and driver binding happen through `zorro_register_driver()`.
- The generic 8390 core calls Hydra-provided reset, header, block input, and block output functions.
- The network stack sees a standard netdev using `hydra_netdev_ops`.
- Hardware interrupt handling is provided by the generic `__ei_interrupt` on `IRQ_AMIGA_PORTS`.

## Risks

- The reset callback only logs that hardware reset is unavailable, so recovery from severe NIC lockups is limited.
- The IRQ is requested at probe rather than open, keeping it allocated while the interface is down.
- Address arithmetic uses fixed Hydra offsets and assumes a 64 KiB board region.
- Endianness is manually handled by `WORDSWAP()` in header reads and by even-byte packet copies.
- The source as inspected contains an apparent extra opening brace in `hydra_block_output()`, a high-priority build risk if present in the active tree.

## Test and Build Signals

Build coverage needs Amiga/Zorro support and the Hydra configuration. Probe should reserve the 64 KiB board region, request `IRQ_AMIGA_PORTS`, read a valid MAC address, initialize the 8390 stopped, and register the netdev. Runtime checks should exercise open/close, RX ring wrap handling, TX shared-memory writes, interrupt handling on a shared Amiga ports IRQ, and behavior after transmit timeouts where reset support is intentionally weak.
