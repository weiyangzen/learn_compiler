# Research: sources/linux/arch/m68k/emu/nfeth.c

## Purpose
This file implements an ARAnyM NatFeat Ethernet driver. It exposes up to eight virtual NICs as Linux `net_device` instances and forwards transmit, receive, and interrupt-handling operations to the emulator NatFeat API.

## Important APIs/Data Structures
- `enum` NatFeat operation numbers such as `XIF_START`, `XIF_READBLOCK`, and `XIF_GET_MAC`.
- `struct nfeth_private`: per-device state containing the NatFeat unit number.
- `nfeth_netdev_ops`: open, stop, xmit, timeout, and address-management operations.
- `recv_packet()`: receive path that reads packet length, allocates an skb, fetches data, and feeds it to `netif_rx()`.
- `nfeth_interrupt()`: shared IRQ handler that reads a bitmask of pending interfaces and services each one.
- `nfeth_probe()`: allocates and registers one virtual NIC if a MAC address exists.
- `nfeth_init()` / `nfeth_cleanup()`: module init/exit for feature discovery, IRQ registration, probing, and teardown.

## Control Flow
Initialization resolves the `ETHERNET` feature, queries the API version and interrupt level, requests a shared IRQ, and probes up to eight units by asking each for a MAC address. For each present device, `nfeth_probe()` allocates an Ethernet netdev, sets the MAC, registers it, and logs host/local IP strings fetched from NatFeat. Opening a device calls `XIF_START` and starts the TX queue; stopping calls `XIF_STOP`. Receive interrupts call `XIF_IRQ` to fetch a pending-unit bitmask, then `recv_packet()` and a second `XIF_IRQ` ack per serviced unit.

## Dependencies
The file depends on `natfeat.c`, the Linux networking core, Ethernet helpers, and physical-address translation for packet buffers.

## Integration Points
This driver is the emulator-side network bridge and depends on the NatFeat base layer plus the generic network stack. It registers ordinary Linux netdevs, so upper layers treat them like standard Ethernet interfaces.

## Risks
Transmit and receive NatFeat return values are barely checked. The interrupt handler multiplexes all units through a shared IRQ and a NatFeat-maintained bitmask, so emulator-side bugs can manifest as lost or repeated packets across multiple interfaces.

## Test/Build Signals
- Built when `CONFIG_NFETH` is enabled.
- Runtime signals include the reported NatFeat Ethernet API version, successful IRQ registration, visible `eth` devices, and packet traffic.
- No self-tests exist.
