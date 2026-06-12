# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc15d.h

## Purpose
`soc15d.h` defines SOC15/GFX9 PM4 packet encodings and multimedia command opcodes used by ring emitters, command submission helpers, and packet parsers.

## Important APIs/Data Structures
The file is macro-only. Important groups include packet type builders and decoders (`PACKET0`, `PACKET2`, `PACKET3`, `PACKET3_COMPUTE`, `CP_PACKET_GET_TYPE`, `CP_PACKET3_GET_OPCODE`), `PACKETJ` helpers, many `PACKET3_*` opcode constants and field encoders, and VCE/HEVC command constants such as `VCE_CMD_IB_VM`, `VCE_CMD_REG_WAIT`, and `HEVC_ENC_CMD_FENCE`.

## Control Flow
There is no executable control flow. Control is encoded into GPU command buffers by composing headers and payload fields with these macros. Consumers use the macros to construct PM4 packets, interpret existing headers, and select packet-specific command fields.

## Dependencies
The macros depend on general bitfield helpers such as `REG_SET()` and on callers supplying values already constrained to the expected hardware field widths. They also assume PM4 packet formats compatible with SOC15/GFX9-era command processors.

## Integration Points
GFX, SDMA-adjacent synchronization, VM/TLB invalidation, queue mapping, event writes, acquire/release memory, cleaner shader dispatch, VCE, and HEVC encoder code can include this header when emitting command streams.

## Risks
Incorrect packet counts, opcode values, address shifts, or cache-policy fields can cause GPU hangs or command processor faults. Some macros mask fields while others simply shift values, so callers must validate inputs. Duplicate-looking definitions such as `EVENT_TYPE` and `DATA_SEL` in different packet contexts can be confusing but match local packet sections.

## Test/Build Signals
Compilation verifies macro names only when consumers instantiate them. Runtime validation requires ring tests, command submission tests, VM flush tests, queue map/unmap paths, and media encode/decode command paths. This header itself has no standalone test hook.
