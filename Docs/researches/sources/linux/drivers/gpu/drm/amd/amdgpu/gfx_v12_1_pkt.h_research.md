# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1_pkt.h

## Purpose

`gfx_v12_1_pkt.h` defines GFX 12.1 PM4 packet construction macros and packet-specific bitfield helpers. It is the command-stream encoding companion used by `gfx_v12_1.c` to emit KIQ, compute ring, fence, cache, TLB, queue-management, and register-access packets.

The file centralizes packet type constants, generic packet header builders, opcode values for PACKET3 commands, and field encoders for the packet bodies relevant to AMDGPU GFX 12.1.

## Important APIs and Data Structures

- Generic packet helpers:
  - `PACKET_TYPE0` through `PACKET_TYPE3` identify PM4 packet classes.
  - `CP_PACKET_GET_TYPE()`, `CP_PACKET_GET_COUNT()`, `CP_PACKET0_GET_REG()`, and `CP_PACKET3_GET_OPCODE()` decode packet headers.
  - `PACKET0(reg, n)`, `PACKET2(v)`, `PACKET3(op, n)`, and `PACKET3_COMPUTE(op, n)` construct packet headers.
- Core PACKET3 opcodes include `NOP`, `WRITE_DATA`, `WAIT_REG_MEM`, `INDIRECT_BUFFER`, `COPY_DATA`, `EVENT_WRITE`, `RELEASE_MEM`, `DMA_DATA`, `ACQUIRE_MEM`, register load/set packets, `INVALIDATE_TLBS`, `SET_RESOURCES`, `MAP_QUEUES`, `UNMAP_QUEUES`, and `QUERY_STATUS`.
- Packet-body helpers encode fields for:
  - `WRITE_DATA`: destination selection, scope/mode, address increment, confirmation, die IDs, temporal hints, and cooperative disable.
  - `WAIT_REG_MEM`: comparison function, memory/register space, operation mode, die routing, MES interrupt/action, and temporal hints.
  - `COPY_DATA`: source/destination selection, scope, mode, temporal hints, count, remote mode, die IDs, and status.
  - `RELEASE_MEM`: event type/index, GCR cache actions, destination, MES interrupt action, interrupt selection, and data selection.
  - `DMA_DATA` and `ACQUIRE_MEM`: source/destination/cache command fields.
  - `INVALIDATE_TLBS`: destination, all-hub, PASID, and flush type.
  - Queue management packets: `SET_RESOURCES`, `MAP_QUEUES`, `UNMAP_QUEUES`, and `QUERY_STATUS` field encoders.

There are no C structs or functions in this header; it is entirely preprocessor definitions.

## Control Flow

The header has no runtime control flow. Its macros are expanded at compile time into constants written to AMDGPU rings. In `gfx_v12_1.c`, these macros form the PM4 streams for:

- KIQ queue setup and queue map/unmap/status commands.
- Ring tests through register writes and WRITE_DATA IBs.
- Compute IB submission through `PACKET3_INDIRECT_BUFFER`.
- Fences through `PACKET3_RELEASE_MEM` or KIQ `PACKET3_WRITE_DATA`.
- Pipeline synchronization through `PACKET3_WAIT_REG_MEM`.
- VM/TLB maintenance through `PACKET3_INVALIDATE_TLBS` and GFXHUB flush helpers.
- Memory synchronization through `PACKET3_ACQUIRE_MEM`.

## Dependencies

`PACKET2(v)` uses `REG_SET(PACKET2_PAD, (v))`, so the including environment must define `REG_SET` and the generated field macros used by that pattern. Most other macros are self-contained shifts and masks.

The numeric opcode and bitfield values must match the GFX 12.1 PM4 hardware specification. Consumers depend on AMDGPU ring-writing helpers to place these encoded dwords into command buffers.

## Integration Points

- `gfx_v12_1.c` includes this header and directly uses many packet macros for KIQ PM4 functions and ring callbacks.
- The packet definitions indirectly integrate with the firmware command processor, MEC/RS64 queue firmware, MES/KIQ behavior, fence handling, cache management, and VM invalidation.
- The macros are part of the per-generation AMDGPU packet vocabulary; they should stay aligned with GFX 12.1 register and command processor expectations rather than generic GFX versions.

## Risks

- Bitfield macro errors can silently generate malformed GPU commands. This can lead to hangs, missed fences, stale TLB/cache state, or queue misconfiguration.
- Some macros lack defensive masking around all fields, while others mask inputs. Callers must pass values in the expected range.
- The `INDIRECT_BUFFER_TEMPORAL(x)` definition appears syntactically suspicious because it has an unmatched closing parenthesis in the macro body. It may be unused, but using it would likely break compilation.
- `COPY_DATA_SRC_DST_REMOTE_MODE(x)` has precedence-sensitive masking and shifting syntax. Callers should verify generated values before relying on it.
- Packet count arguments must match the number of following dwords. The header cannot enforce count/body consistency.
- Hardware comments encode important semantics such as destination selectors and temporal modes; drift from the actual PM4 spec would be hard to detect without hardware tests.

## Test and Build Signals

- Compilation validates macro syntax only for definitions that are expanded by code; unused broken macros may remain latent.
- Build coverage of `gfx_v12_1.c` exercises commonly used packet builders such as `PACKET3`, `WRITE_DATA_*`, `WAIT_REG_MEM_*`, `PACKET3_RELEASE_MEM_*`, `PACKET3_ACQUIRE_MEM_*`, `PACKET3_INVALIDATE_TLBS_*`, and queue-management encoders.
- Runtime signals include successful ring tests, IB tests, fence completion, queue map/unmap behavior, TLB invalidation correctness, and lack of GPU hangs during CP/KIQ/KCQ bring-up.
- Packet changes should be validated by inspecting emitted dwords against the GFX 12.1 PM4 specification and by running hardware or emulator tests that exercise each affected packet path.
