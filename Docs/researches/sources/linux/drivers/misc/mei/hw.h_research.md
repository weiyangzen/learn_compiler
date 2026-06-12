# Research: sources/linux/drivers/misc/mei/hw.h

## Purpose
`hw.h` defines the shared MEI hardware/protocol contract: timeouts, HBM version and feature gates, command IDs, status enums, MEI message headers, extended headers, client-property payloads, DMA ring payloads, capability payloads, and client DMA payloads.

## Important APIs/Data Structures
Key constants include MEI startup and power-management timeouts, `HBM_MAJOR_VERSION`/`HBM_MINOR_VERSION`, per-feature minimum HBM versions, and HBM command IDs. Major structures include `struct mei_msg_hdr`, `struct mei_bus_message`, `struct mei_hbm_cl_cmd`, `struct hbm_version`, host start/stop/enum/property messages, `struct mei_client_properties`, connect/disconnect messages, `struct hbm_flow_control`, notification messages, DMA descriptors and `struct hbm_dma_ring_ctrl`, capability request/response, and client DMA map/unmap structures. Extended header support includes vtag and GSC H2F/F2H TLVs plus iterator helpers.

## Control Flow
The file contains inline extended-header iterator helpers but no driver workflow. Its structures are serialized by `hbm.c`, parsed by `interrupt.c`, and used by hardware backends when computing message slots and payload lengths.

## Dependencies
It includes `<linux/mei.h>` for public MEI types and uses kernel macros such as `BIT()` and `GENMASK()`. It is included by hardware-specific headers and source files throughout this subset.

## Integration Points
`hbm.c` uses command IDs and HBM payload structures for protocol negotiation and control messages. `interrupt.c` uses `struct mei_msg_hdr` and extended-header helpers to validate and route incoming data. `main.c` reports driver HBM version through sysfs. Hardware backends write/read these headers over their transport-specific buffers.

## Risks
This header mirrors firmware ABI layout, so packing, bitfield widths, and command values are high risk. Changing any structure can break wire compatibility. `mei_msg_hdr::length` is a 9-bit field while `MEI_MSG_MAX_LEN_MASK` uses `GENMASK(9, 0)`, so callers must rely on existing helper logic and protocol constraints. Extended header parsing requires careful size validation by callers.

## Test/Build Signals
Build signals include successful compilation of all MEI backends and HBM code. Runtime signals include HBM version negotiation, correct client property enumeration, working vtag/GSC/DMA features when negotiated, and absence of corrupted-header or protocol mismatch resets.
