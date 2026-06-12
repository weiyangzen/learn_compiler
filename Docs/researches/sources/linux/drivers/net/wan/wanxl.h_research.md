# Research: sources/linux/drivers/net/wan/wanxl.h

## Purpose
`wanxl.h` defines the shared ABI between the wanXL Linux host driver and the wanXL card firmware. It names doorbell bits, packet states, buffer sizes, PLX mailbox offsets, descriptor formats, and per-port shared status layout.

## Important APIs/data structures
Key constants include TX/RX buffer counts, `RX_QUEUE_LENGTH`, packet status values (`PACKET_EMPTY`, `PACKET_FULL`, `PACKET_SENT`, `PACKET_UNDERRUN`), host-to-card and card-to-host doorbell bit numbers, `BUFFER_LENGTH`, `BUFFERS_ADDR`, PLX mailbox/doorbell offsets, and status field offsets. In C builds, `desc_t` describes a DMA descriptor and `port_status_t` describes per-port shared fields for open state, cable status, RX error counters, parity, encoding, clocking, and TX descriptors.

## Control flow
The header has no executable control flow. Its constants determine memory layout and event interpretation in both `wanxl.c` and `wanxlfw.S`.

## Dependencies
The header references `HDLC_MAX_MRU` via including contexts and uses conditional `__ASSEMBLER__` sections so the same definitions can be consumed by C and assembly.

## Integration points
It is included by the host driver and firmware source. Any change to buffer counts, descriptor layout, offsets, or doorbell bits requires rebuilding firmware and host together, as the file comment states.

## Risks
This is an ABI file: mismatches between host and firmware corrupt DMA descriptors or event signaling. Alignment and offset definitions are critical across C and assembly. `QUICC_MEMCPY_USES_PLX` and `DETECT_RAM` alter firmware behavior and must remain compatible with host assumptions.

## Test/build signals
Build signals include successful assembly of firmware and C compilation of `wanxl.c`. Runtime validation includes correct open/close doorbells, TX/RX descriptor ownership transitions, cable event delivery, and no shared-memory offset mismatches.
