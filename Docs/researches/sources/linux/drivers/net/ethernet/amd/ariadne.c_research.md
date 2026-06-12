# Research: sources/linux/drivers/net/ethernet/amd/ariadne.c

## Purpose

This file implements the Amiga Zorro-II Village Tronic Ariadne Ethernet driver for an Am79C960 PCnet-ISA-compatible controller. It owns Zorro probing/removal, board RAM descriptor setup, PCnet CSR/ISACSR programming, TX/RX handling, interrupt processing, multicast/promiscuous mode, stats, timeout recovery, and module registration.

## Important APIs/Data Structures

- `struct ariadne_private` stores descriptor pointers, packet-buffer pointers, TX/RX producer/consumer indexes, and a TX-full flag.
- `struct lancedata` defines the layout placed in Ariadne board RAM: TX descriptors, RX descriptors, TX buffers, and RX buffers.
- Endian helpers `swapw()`, `lowb()`, `swhighw()`, and `swloww()` convert CPU values into the controller's byte-swapped register/descriptor format.
- `memcpyw()` copies packet data as 16-bit words into word-accessed board RAM.
- `ariadne_netdev_ops` exports open, close, start transmit, timeout, get stats, receive-mode, MAC validation, and MAC address update callbacks.
- `ariadne_zorro_tbl` and `ariadne_driver` bind the driver to the Ariadne Zorro product ID.

## Control Flow

- `ariadne_init_one()` reserves the PCnet register and RAM windows, allocates an Ethernet device, derives the MAC address from the Zorro serial number with the Ariadne OUI, maps Zorro addresses into CPU virtual addresses, assigns netdev ops, registers the netdev, and stores driver data.
- `ariadne_open()` resets/stops the controller, verifies the chip ID as Am79C960, initializes descriptor rings, programs CSR3/CSR4, clears multicast filters, sets the MAC address in PADR CSRs, points TX/RX ring-base CSRs at board RAM, sets ring lengths, enables media auto-select and LEDs, starts the queue, requests the shared Amiga ports IRQ, and starts the controller.
- `ariadne_start_xmit()` pads short packets, copies data into the current TX buffer, writes descriptor length/status in the required order, gives ownership to hardware, advances TX indexes, triggers TDMD, and stops the queue if the next descriptor is not free.
- `ariadne_interrupt()` loops over pending CSR0 error/RX/TX bits, acknowledges them, drains RX packets through `ariadne_rx()`, processes TX completions and errors, updates stats, wakes the queue after TX space returns, and re-enables interrupts.
- `ariadne_rx()` consumes host-owned RX descriptors, validates STP/ENP and error flags, allocates skbs, copies packets to linear skb data, passes them up with `netif_rx()`, updates stats, and returns descriptors to hardware.
- `set_multicast_list()` stops and restarts the controller to set promiscuous mode or a coarse multicast filter.

## Dependencies

- Linux netdevice, etherdevice, skbuff, interrupt, Zorro, module, and bitops APIs.
- Amiga m68k headers for Zorro-II address conversion and shared Amiga IRQs.
- `ariadne.h` supplies PCnet CSR/ISACSR constants, descriptor formats, descriptor flags, PIT register layout, and board offsets.

## Integration Points

- The Zorro bus creates/removes devices through `ariadne_driver`.
- The Linux network stack uses the `net_device_ops` table for data path and configuration.
- `IRQ_AMIGA_PORTS` is shared, so the ISR checks the controller's `INTR` bit before claiming the interrupt.
- Board RAM access is word-oriented and descriptor/register values are pre-swapped to match the Am79C960/Ariadne layout.

## Risks

- This snapshot shows an extra closing brace after `ariadne_close()`, which appears to be a compile-time syntax error.
- Descriptor ownership and byte-swapped status bits are hand-managed; incorrect write order can let hardware consume a partial descriptor.
- Multicast filtering intentionally falls back to all multicast for non-empty lists, relying on upper-layer filtering rather than precise hardware filtering.
- TX queue management uses `cur_tx`, `dirty_tx`, and descriptor status; pointer drift can wedge the queue or trigger the out-of-sync diagnostic.
- RX allocation failure can leave descriptors owned by the host until ring pressure forces a drop.

## Test/Build Signals

- Build signal: compilation of this file should catch syntax issues and validate all `ariadne.h` register/flag definitions.
- Probe signal: successful Zorro probe logs "Ariadne at" with base address and MAC address.
- Open signal: chip ID checks should identify Am79C960; failure logs indicate missing or wrong AMD Ethernet chip.
- Runtime signal: RX/TX packet stats, collision/error stats, CSR112 missed-frame count, and timeout reset logs provide driver health signals.
