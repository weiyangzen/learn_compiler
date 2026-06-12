# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi_packets.h

## Purpose
This header defines the Gaudi command-packet format used by queue managers and command processors. It is a core submission ABI: packet IDs, common header layout, packet-specific payload structs, and field masks for encoding control words.

## Important APIs/data structures
Core packet identifiers:
- `enum packet_id` with types such as `PACKET_WREG_32`, `PACKET_WREG_BULK`, `PACKET_MSG_LONG`, `PACKET_MSG_SHORT`, `PACKET_CP_DMA`, `PACKET_REPEAT`, `PACKET_MSG_PROT`, `PACKET_FENCE`, `PACKET_LIN_DMA`, `PACKET_NOP`, `PACKET_STOP`, `PACKET_ARB_POINT`, `PACKET_WAIT`, `PACKET_LOAD_AND_EXE`.

Common header and control fields:
- `PACKET_HEADER_PACKET_ID_SHIFT/MASK`.
- `GAUDI_PKT_CTL_*` for opcode and barrier bits.

Important payload structs:
- `struct gaudi_packet`: generic 64-bit header plus flexible packet payload.
- `struct packet_nop`, `struct packet_stop`, `struct packet_wreg32`, `struct packet_wreg_bulk`.
- `struct packet_msg_long`, `struct packet_msg_short`, `struct packet_msg_prot`.
- `struct packet_fence`, `struct packet_lin_dma`, `struct packet_arb_point`, `struct packet_repeat`, `struct packet_wait`, `struct packet_load_and_exe`, `struct packet_cp_dma`.

Important field-mask groups:
- Short message fields for SOB/monitor sync.
- Fence configuration and predicate fields.
- Linear DMA controls such as completion, linear mode, memset, and destination address packing.
- Load-and-execute destination selector.

## Control flow
This header defines packet-level control flow for the device:
1. Software constructs a packet header encoding a `packet_id`.
2. It fills the matching payload struct and per-packet control fields.
3. The queue manager or command processor reads packet streams and dispatches behavior based on the header type.
4. Some packet types modify execution flow directly: `FENCE`, `WAIT`, `REPEAT`, `ARB_POINT`, `STOP`, and `LOAD_AND_EXE`.

Unlike many headers in this set, the control-flow meaning is intrinsic to the data structures here rather than external naming alone.

## Dependencies
Direct dependencies:
- `<linux/types.h>` for little-endian and fixed-width integer types.

Implicit dependencies:
- Queue-manager submission code that serializes these structs into PQ memory.
- Validation code that checks packet legality.
- Hardware documentation or companion driver code that defines valid opcodes and address bases.

## Integration points
- Command submission and ring-buffer construction.
- Fence/synchronization and SOB monitor flows.
- DMA operations, register programming, and chained execution.
- Any parser or debugger that decodes captured Gaudi packet streams.

This header is tightly integrated with the QM register-map headers and queue entry sizing constants elsewhere in the Gaudi include tree.

## Risks
- The structs form a hardware ABI; layout, endianness, and packing must remain exact.
- The file provides raw masks and shifts but not higher-level constructors, so callers must assemble values correctly.
- Flexible-array payloads such as `packet_wreg_bulk.values[]` require careful sizing and alignment by the caller.
- Some packet types affect execution ordering and synchronization, so malformed control bits can create hard-to-debug hangs.

## Test/build signals
- Compile-time type checking is good for struct field access but does not validate binary encoding.
- Strong runtime validation would include packet-builder unit tests, submission-path tests, and hardware execution tests for fence/wait/DMA behaviors.
- The header comment explicitly states the kernel driver uses the common header for validation, which is a useful integration signal.

