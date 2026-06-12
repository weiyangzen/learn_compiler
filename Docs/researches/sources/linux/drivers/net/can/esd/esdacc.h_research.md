# Research: sources/linux/drivers/net/can/esd/esdacc.h

## Purpose
Private hardware contract for the ESDACC controller and esd 402 PCI wrapper. It defines overview/core register offsets, feature and control masks, bus-master DMA message formats, shared state structures, register access helpers, reset helper, and function prototypes.

## Important APIs/data structures
Important structures include `union acc_bmmsg` and its message variants for RX/TX done, TX abort, overrun, bus error, error state changes, timeslice, hardware timer, and hotplug; `struct acc_bmfifo` for DMA message queue state; `struct acc_core` for per-CAN-core state; `struct acc_ov` for card overview state; and `struct acc_net_priv` embedding `struct can_priv`. A static assertion guarantees each bus-master message is 32 bytes.

## Control flow
Inline helpers perform big-endian core and overview register reads/writes, set/clear bit masks, check reset mode, write native-endian TX data words, and reset the FPGA plus I2C add-on detection delay. The header itself declares the shared controller functions implemented in `esdacc.c`.

## Dependencies
It depends on Linux bit helpers, SocketCAN device structures, netdevice APIs, kernel types, and unit constants.

## Integration points
The PCI wrapper allocates and fills `struct acc_ov` and `struct acc_core` instances, while `esdacc.c` uses the same definitions to operate hardware and decode DMA messages. Netdevice private data links each CAN interface back to its core and overview.

## Risks
The DMA message structures are a hardware ABI; padding, alignment, or size changes would break bus-master decoding. Register access is primarily big-endian, with a special no-swap write path for data payloads. `struct can_priv` must remain first in `struct acc_net_priv`.

## Test/build signals
Compile-time signals include the static assertion on `union acc_bmmsg` size and successful shared function prototype matching. Runtime validation appears through correct DMA FIFO pointer setup, message decoding, and register read/write behavior.
