# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/hbm.h

## Purpose
Defines the ISHTP Host Bus Message wire protocol, HBM command opcodes, fixed-client system-state messages, DMA negotiation packets, HBM states, and public HBM helper prototypes.

## Important APIs/data structures
Defines `struct ishtp_msg_hdr`, `struct ishtp_bus_message`, HBM version/start/stop/enum/property/connect/flow-control packet structures, `struct dma_alloc_notify`, `struct dma_xfer_hbm`, system-state packets, and `enum ishtp_hbm_state`. Inline `ishtp_hbm_hdr()` initializes bus-message headers. Prototypes cover startup, client connect/disconnect/flow control, receive dispatch, fixed-client handling, subscriber queries, and suspend/resume notifications.

## Control flow
The header encodes protocol phases: idle, start, started, enumerate clients, fetch properties, working, stopped. Command values distinguish host requests, firmware responses, fixed-client system-state traffic, DMA allocation, DMA transfer, and acknowledgments.

## Dependencies
Includes Linux UUID support and forward-declares ISHTP device/client/header types. Wire structs use packed layout and little fixed-width fields consumed by `hbm.c`, `client.c`, and loader code.

## Integration points
Shared by the ISHTP core, client layer, DMA layer, loader fixed client, and power-management paths that send suspend/resume state to firmware.

## Risks
Bitfield layout in `struct ishtp_msg_hdr` is ABI-sensitive. Packed protocol structs must match firmware exactly. Constants such as client address 13 for system state and DMA opcodes are cross-component contracts with firmware.

## Test/build signals
Build validates struct names and prototypes across ISHTP files. Runtime protocol negotiation, DMA transfer, and suspend/resume notifications are the practical compatibility tests.
