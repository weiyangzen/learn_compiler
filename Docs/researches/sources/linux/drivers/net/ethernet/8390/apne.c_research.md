# Research: sources/linux/drivers/net/ethernet/8390/apne.c

## Purpose

This file implements the Amiga Linux PCMCIA NE1000/NE2000-compatible Ethernet driver for Amiga 1200-class hardware. It detects an Amiga PCMCIA Ethernet card, initializes the Gayle/PCMCIA configuration space, probes an 8390-compatible NIC at a fixed I/O base, supplies board-specific remote-DMA callbacks to the generic 8390 core, wraps the Amiga PCMCIA interrupt source, and registers a net_device.

## Important APIs/Data Structures

- `apne_probe()` performs platform/card detection, allocates an 8390 netdev, validates PCMCIA CIS tuples, initializes PCMCIA I/O, reserves the I/O region, calls `apne_probe1()`, and registers the netdev.
- `apne_probe1()` resets the NIC, reads the station-address PROM, distinguishes NE1000/NE2000 and Ctron variants, sets pages and word width, installs IRQ handling, fills `struct ei_device`, and calls `NS8390_init()`.
- Board callbacks `apne_reset_8390()`, `apne_get_8390_hdr()`, `apne_block_input()`, and `apne_block_output()` implement reset and remote-DMA transfers for the generic 8390 core.
- `apne_interrupt()` translates Amiga PCMCIA interrupt status into a call to `ei_interrupt()`.
- `init_pcmcia()` resets and configures PCMCIA voltage, speed, write enable, I/O config byte, and configuration-register offset.
- `apne_dev`, `apne_owned`, and `apne_msg_enable` track the single supported device instance and debug settings.

## Control Flow

- Module init calls `apne_probe()` and stores the returned netdev.
- Probe exits early unless the machine is Amiga, no APNE device is already owned, PCMCIA hardware is present, and a PCMCIA card is inserted.
- Without manual configuration, probe reads `CISTPL_FUNCID` and requires a network-function tuple before configuring the card.
- `apne_probe1()` resets the NIC through the NE reset port, programs a small register sequence to read the PROM, determines byte/word width, validates known PROM signatures, assigns MAC address, requests `IRQ_AMIGA_PORTS`, initializes 8390 private state, starts the core with `NS8390_init(dev, 0)`, acknowledges/enables PCMCIA interrupts, and marks the device owned.
- RX header and packet reads program 8390 remote-DMA registers, read bytes or words from `NE_DATAPORT`, acknowledge remote-DMA completion, and clear `ei_status.dmaing`.
- TX writes program remote-DMA write registers, push bytes or words to `NE_DATAPORT`, wait up to 20 ms for `ENISR_RDC`, and reset/reinitialize the 8390 on timeout.
- Module exit unregisters the netdev, disables PCMCIA IRQ, frees IRQ, resets PCMCIA, releases the fixed I/O region, and frees the netdev.

## Dependencies

- Generic 8390 core declarations and functions from `8390.h` and `8390.o`.
- Amiga architecture headers and hardware helpers for Gayle, Amiga interrupts, PCMCIA tuples, reset, voltage, access speed, IRQ acknowledge/enable/disable, and card insertion.
- Port I/O helpers `inb`, `outb`, `inw`, and `outw`.
- Linux netdevice, Ethernet address, IRQ, jiffies, module parameter, and region-resource APIs.
- Kconfig symbol `APNE` depends on `AMIGA_PCMCIA` and selects `CRC32`; the Makefile links `apne.o 8390.o`.

## Integration Points

- Uses `alloc_ei_netdev()` and then assigns `dev->netdev_ops = &ei_netdev_ops` for the generic 8390 netdev operations.
- Supplies the board-specific callback table in `ei_status` so `lib8390.c` can reset hardware and move packets.
- Shares `IRQ_AMIGA_PORTS`; `apne_interrupt()` first checks Gayle/PCMCIA interrupt bits to decide whether the interrupt belongs to this device.
- Exposes `msg_enable` as a read-only module parameter for netdevice debug message masks.
- Supports optional compile-time manual configuration macros for PCMCIA config, offset, and MAC address.

## Risks

- Some error paths after disabled PCMCIA IRQ have comments questioning whether the IRQ should be re-enabled, so probe failure behavior is subtle.
- The driver assumes a fixed I/O base `0x300` and a single owned device, which limits hotplug or multiple-card scenarios.
- Remote-DMA transfer functions rely on `ei_status.dmaing` serialization; unexpected reentry logs errors and abandons the transfer.
- Word-width detection and PROM signature handling are inherited NE-compatible heuristics and can reject unusual clones.
- TX remote-DMA timeout performs reset and full 8390 reinitialization, which may disrupt in-flight state.

## Test/Build Signals

- Build signal: `CONFIG_APNE` should compile `apne.o` with `8390.o` and resolve Amiga PCMCIA and 8390 core symbols.
- Probe signal: logs should show PCMCIA card detection, NE-compatible card type, MAC address, and successful `register_netdev()`.
- Runtime signal: RX/TX traffic should exercise byte and word remote-DMA paths, PCMCIA interrupt masking/acknowledgement, and 8390 core callbacks.
- Failure signal: "no reset ack", "not an ethernet card", "not found", DMA conflict logs, and "timeout waiting for Tx RDC" identify the key detection and transfer failure modes.
