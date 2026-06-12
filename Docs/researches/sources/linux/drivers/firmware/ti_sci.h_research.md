# Research: sources/linux/drivers/firmware/ti_sci.h

## Purpose
This header defines the private TI SCI wire protocol used by `ti_sci.c`. It enumerates message IDs, generic request/response flags, and packed request/response layouts for device control, clocks, low-power management, resource management, IRQ routing, NAVSS/ring/PSI-L/UDMAP configuration, and processor control.

## Important APIs and Data Structures
- `struct ti_sci_msg_hdr` is the common packed header containing message type, host, sequence ID, and flags for ACK/NACK semantics.
- Generic message IDs include revision, reboot, wake reason, goodbye, and firmware capability query.
- Device structures cover set/get device state and reset state, with software state constants for auto-off, retention, and on, plus hardware state constants for off/on/transitioning.
- Clock structures cover state, parent selection, parent count, frequency query/set/get, and extended 32-bit clock IDs via sentinel value `255`.
- Low-power structures cover prepare-sleep, IO isolation, wake reason, device constraints, and latency constraints.
- Resource-management structures cover resource ranges, IRQ routes, ring configuration, PSI-L pair/unpair, UDMAP RX flow configuration, UDMAP TX/RX channel configuration, and processor request/release/handover/config/status.

## Control Flow
This file has no executable control flow. It constrains the runtime flow in `ti_sci.c`: each command helper chooses one `TI_SCI_MSG_*` ID, casts the transfer buffer to the matching request struct, sends it through the mailbox transport, then casts the response buffer to the matching response struct and checks `TI_SCI_FLAG_RESP_GENERIC_ACK`.

Several structures encode protocol compatibility rules. Clock IDs, parent IDs, and parent counts use compact 8-bit fields when values are below `255` and adjacent 32-bit fields otherwise. Resource range responses can contain two discontiguous ranges. Low-power prepare sleep can request no response for Partial-IO mode.

## Dependencies
- Kernel integer types and bit helpers are assumed through the including C file and public TI SCI headers.
- All structures are `__packed`, so users must preserve exact field order and size for firmware ABI compatibility.
- Constants align with the TI SCI firmware specification and the public operation definitions in `<linux/soc/ti/ti_sci_protocol.h>`.

## Integration Points
- `ti_sci.c` is the direct consumer and maps these private wire layouts to the public TI SCI operation table.
- Downstream clients do not include this header directly; they interact through public protocol handles and request structs from `ti_sci_protocol.h`.
- Firmware compatibility is defined by these numeric message IDs and field layouts, so additions must be coordinated with firmware ABI support.

## Risks
- Any field reorder, type-width change, or removal can break the mailbox ABI even if C compilation still succeeds.
- Several protocol families have similarly named legacy and newer UDMAP IDs; using the wrong ID with the wrong payload would produce firmware NACKs or misconfiguration.
- Sentinel handling for values `>= 255` is easy to miss when adding new clock-related helpers.
- Packed unaligned 64-bit fields require care on architectures where direct access may be expensive or constrained.

## Test/Build Signals
- Build failures usually appear as missing protocol symbols or structure field mismatches in `ti_sci.c`.
- Runtime validation comes from firmware ACKs for each message class, especially clock IDs over 254, split resource ranges, and low-power capability paths.
- ABI regression checks should compare packed structure sizes and offsets against the firmware specification when modifying this file.
