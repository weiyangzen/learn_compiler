# Research: sources/linux/include/linux/fsl/bestcomm/fec.h

## Purpose
`fec.h` declares BestComm task support for Freescale Ethernet Controller RX and TX descriptor processing.

## Important APIs/Data Structures
`struct bcom_fec_bd` contains status and SKB physical address. TX status bits include transmit frame done, transmit CRC, and append bad CRC. RX status bits mark last buffer, broadcast, multicast, length violation, non-octet alignment, CRC error, overrun, truncation, length mask, and combined error mask. APIs initialize, reset, and release RX/TX tasks.

## Control Flow
The Ethernet driver initializes RX and TX BestComm tasks with queue and FIFO parameters, processes descriptor completion status, resets tasks when needed, and releases resources at teardown.

## Dependencies
It relies on `struct bcom_task`, `phys_addr_t`, and shared BestComm descriptor queue behavior.

## Integration Points
Freescale FEC network drivers integrate this header with BestComm DMA rings and network buffer management.

## Risks
RX error flags and length mask must be interpreted correctly before handing packets to the network stack. FIFO physical address and max buffer sizing must match hardware.

## Test/Build Signals
Network driver builds, RX/TX traffic, descriptor reset, error-frame handling, multicast/broadcast flags, and queue teardown are relevant signals.
