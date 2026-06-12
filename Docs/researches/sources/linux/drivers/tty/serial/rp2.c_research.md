# Research: sources/linux/drivers/tty/serial/rp2.c

## Purpose
Implements the Comtrol RocketPort EXPRESS/INFINITY PCI multiport serial cards. It registers `ttyRP` UARTs, maps the PCI BARs, loads port firmware from `rp2.fw`, initializes one or two ASICs, and services per-channel serial interrupts.

## Important APIs/Data Structures
`struct rp2_card` tracks the PCI device, BAR mappings, card-level spinlock, port count, minor allocation, and allocated `struct rp2_uart_port` array. `struct rp2_uart_port` embeds `struct uart_port` and stores ASIC/channel MMIO bases plus firmware ucode address. `rp2_uart_ops` supplies serial-core callbacks for TX/RX control, modem control, termios, startup/shutdown, and port verification. The PCI ID table encodes card capabilities with `RP_CAP(ports, smpte)`.

## Control Flow
Module init registers the `ttyRP` UART driver and PCI driver. PCI probe allocates card state, enables the device with managed PCI helpers, maps BAR0/BAR1, decodes the number of ports from the device id, allocates a contiguous minor range, initializes FPGA/ASIC IRQ routing, requests `rp2.fw`, initializes each hardware port, and calls `uart_add_one_port()` for every port. Startup flushes FIFOs, enables RX and modem-status interrupts, configures RX trigger level, clears channel status, and unmasks the channel interrupt. The shared PCI IRQ dispatches per ASIC by reading channel status masked by channel IRQ mask, then each channel handler drains RX, fills TX, and wakes modem-status waiters.

## Dependencies
Depends on PCI core, firmware loading, serial core, tty flip buffers, DMA-free MMIO access, shared IRQ support, and `CONFIG_SERIAL_RP2_NR_UARTS` for the global minor budget. Runtime requires firmware file `rp2.fw`; the module declares `MODULE_FIRMWARE(RP2_FW_NAME)`.

## Integration Points
Integrates with serial core through `rp2_uart_driver` and with PCI through `rp2_pci_driver`. Port minors are allocated globally by `rp2_alloc_ports()` and are not reclaimed for individual hot-unplug. The firmware image is copied into per-port ucode windows, and the PCI ID table covers multiple RocketPort INFINITY and EXPRESS product ids with 2, 4, 8, 16, or 32 ports.

## Risks
The driver explicitly does not support reclaiming minor ranges after hot-unplug, so repeated card churn can exhaust `CONFIG_SERIAL_RP2_NR_UARTS`. Probe fails if `rp2.fw` is missing. TX empty reporting checks FIFO count because the hardware TXEMPTY bit is noted as unreliable without TX IRQs. Multi-ASIC interrupt demultiplexing assumes port array indexing by local channel number and correct BAR offsets. Firmware programming writes only `min(fw->size, RP2_UCODE_BYTES)`, so too-short or incompatible firmware can leave undefined microcode state.

## Test/Build Signals
Build requires PCI and the RP2 serial config. Runtime signals include PCI match/probe logging the expected port count, successful `rp2.fw` request, all ports registered as `ttyRP*`, shared IRQ delivery, RX exception accounting for parity/framing/overrun/break, TX wakeups, modem-status wakeups, termios changes including hardware/software flow control, and clean `uart_remove_one_port()` for every initialized port on remove.
