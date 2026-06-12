# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/tonga_sdma_pkt_open.h

## Purpose
This header describes open-coded SDMA packet opcodes, sub-opcodes, word offsets, masks, shifts, and field-packing helpers for Tonga-era AMDGPU SDMA command packets. It is a generated-style packet layout contract used by SDMA emitters to build command streams with the exact bit positions expected by firmware/hardware.

## Important APIs/Data Structures
- `SDMA_OP_*` defines primary SDMA packet operations such as NOP, COPY, WRITE, FENCE, TRAP, SEM, POLL_REGMEM, ATOMIC, CONST_FILL, and TIMESTAMP.
- `SDMA_SUBOP_*` defines operation-specific variants, especially copy and timestamp subcommands.
- `SDMA_PKT_HEADER_OP(x)` and `SDMA_PKT_HEADER_SUB_OP(x)` pack generic header fields.
- Per-packet field macros such as `SDMA_PKT_COPY_LINEAR_*` and `SDMA_PKT_COPY_BROADCAST_LINEAR_*` define packet word offsets plus field masks and shifts.
- Address macros split 64-bit source and destination addresses across low/high packet words.

## Control Flow
The file has no executable control flow. Runtime users compose packet dwords by OR-ing opcode, sub-opcode, count, parameter, and address field macros into ring-buffer command packets. The repeated macro groups encode the packet layout word-by-word: header first, count/parameter words next, then source and destination address words.

## Dependencies
The header depends only on C preprocessor semantics and integer bit operations. It intentionally does not include other headers. Its correctness depends on the SDMA packet ABI and on callers supplying values already sized for the documented field masks.

## Integration Points
SDMA ring emission code can include this file to construct binary SDMA packets for copy, broadcast copy, write, timestamp, fence, trap, polling, and related operations. The macros bridge higher-level AMDGPU command submission logic to the hardware command processor format.

## Risks
- Field helpers mask values before shifting but do not validate truncation, so oversized values can silently lose high bits.
- The header is large and repetitive, making generated-definition drift or copy/paste mistakes hard to review manually.
- Packet layout changes must remain synchronized with SDMA firmware/hardware expectations.
- Word offsets are encoded as constants; callers must allocate and write the expected number of dwords for each packet type.

## Test/Build Signals
- Build signal: consumers should compile without conflicting opcode or packet macro definitions.
- Static validation signal: SDMA packet tests or command emitters should verify expected dword encodings for representative packets.
- Runtime signal: SDMA copy/write/fence command streams should complete without ring hangs or invalid packet faults.
