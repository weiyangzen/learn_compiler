# Research: sources/linux/drivers/net/ethernet/8390/pcnet_cs.c

## Purpose

`pcnet_cs.c` is the PCMCIA/Card Services driver for NE2000-compatible NS8390 Ethernet cards. It handles a broad set of PCMCIA IDs, CIS quirks, hardware-address discovery methods, I/O and shared-memory configuration, DL10019/DL10022 MII/EEPROM support, watchdog recovery for lost interrupts, and the 8390 packet path.

## Important APIs and Data Structures

- `struct hw_info` maps known cards to MAC-address offsets/prefixes and flags such as `DELAY_OUTPUT`, `HAS_MISC_REG`, `USE_BIG_BUF`, `IS_DL10019`, `IS_DL10022`, `HAS_MII`, and `USE_SHMEM`.
- `struct pcnet_dev` extends the 8390 netdev allocation with the owning `pcmcia_device`, flags, mapped shared-memory base, watchdog timer, interrupt-staleness state, PHY IDs, link status, and MII reset time.
- `pcnet_netdev_ops` supplies open/close/config/ioctl and generic 8390 TX/stats/multicast/timeout operations.
- Hardware discovery helpers include `get_hwinfo()`, `get_prom()`, `get_dl10019()`, `get_ax88190()`, and `get_hwired()`.
- Transfer callback sets are split between remote-DMA (`dma_*`) and shared-memory (`shmem_*`) implementations.
- `pcnet_ids[]` is a large PCMCIA match table, including entries that request external CIS firmware files.

## Control Flow

`pcnet_probe()` allocates an 8390 netdev plus `struct pcnet_dev`, stores it in `link->priv`, sets PCMCIA config flags, and calls `pcnet_config()`. Configuration tries an ordinary PCMCIA I/O setup first and retries with forced 16 I/O lines if needed. `pcnet_try_config()` loops candidate CIS configurations, requests I/O, enables the device, sets base/IRQ, rejects AX88190 cards that should use `axnet_cs`, and discovers a MAC/hardware profile through CIS memory, PROM, DL10019 registers, AX88190 probing, or module-supplied address.

After hardware info is found, `pcnet_config()` applies user overrides, chooses normal or large buffer page layout, tries shared-memory setup when allowed and available, otherwise falls back to remote DMA, sets 8390 reset/word mode, probes MII for supported D-Link chips, registers the netdev, and reports I/O, IRQ, optional memory, transceiver, and MAC.

Open verifies the card is present, programs misc/MII registers, clears pending interrupts, requests a shared IRQ through `ei_irq_wrapper()`, increments the PCMCIA open count, starts the watchdog timer, and opens the 8390 core. Close closes the core, frees the IRQ, decrements open count, stops the queue, and deletes the watchdog. Suspend/resume detach/reattach open devices and reinitialize the 8390.

## Dependencies

The file depends on PCMCIA Card Services (`cistpl`, `ciscode`, `ds`, `cisreg`), netdevice/etherdevice/MII APIs, timers, log2/roundup helpers, I/O port and MMIO accessors, delays, byteorder, uaccess, and `8390.h`.

## Integration Points

- PCMCIA binding is through `module_pcmcia_driver(pcnet_driver)` and `pcnet_ids[]`.
- The generic 8390 core is used through `ei_*` and `NS8390_init()` functions.
- PCMCIA resources define I/O ports, IRQs, and optional memory windows.
- MII ioctl support is exposed for DL10019/DL10022 chips.
- The watchdog wraps the 8390 interrupt handler to recover when PCMCIA interrupt delivery stalls.

## Risks

- The driver supports many historical card quirks; changes in resource selection can break specific CIS layouts.
- Shared-memory setup writes test patterns into mapped packet memory and has nontrivial offset/window calculations.
- Watchdog-driven interrupt recovery can mask IRQ routing bugs while keeping the interface limping.
- MII/ASIC/EEPROM bit-banging directly manipulates vendor-specific registers and depends on timing/order.
- `use_shmem`, `use_big_buf`, `if_port`, and hardwired MAC module parameters can override autodetection into invalid combinations.
- The inspected source contains duplicated debug/assignment lines, which are maintenance warnings.

## Test and Build Signals

Build coverage requires PCMCIA/Card Services and 8390 support. Probe tests should cover known CIS IDs, failed I/O allocation, retry with 16 I/O lines, MAC discovery through each helper, shared-memory success/failure fallback, large-buffer Socket cards, and AX88190 rejection. Runtime tests should cover open/close with card removal, remote-DMA and shared-memory RX/TX paths, MII ioctl reads/writes, link-change watchdog behavior, transceiver switching, lost-interrupt recovery, suspend/resume, and release cleanup including `iounmap()` for shared memory.
