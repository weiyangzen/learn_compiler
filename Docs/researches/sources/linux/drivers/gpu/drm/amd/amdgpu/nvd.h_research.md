# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nvd.h

## Purpose
`nvd.h` is a Navi PM4 packet definition header. It provides packet type encoders, decoders, opcodes, and bitfield helper macros used by AMDGPU command processor command streams.

## Important APIs/Data Structures
The file is macro-only. Key APIs are `PACKET0(reg, n)`, `PACKET2(v)`, `PACKET3(op, n)`, and `PACKET3_COMPUTE(op, n)`, plus decoders such as `CP_PACKET_GET_TYPE`, `CP_PACKET_GET_COUNT`, `CP_PACKET0_GET_REG`, and `CP_PACKET3_GET_OPCODE`. The opcode namespace covers graphics, compute, memory, synchronization, queue, event, VM, and cache-control packets, including `PACKET3_WRITE_DATA`, `PACKET3_WAIT_REG_MEM`, `PACKET3_INDIRECT_BUFFER`, `PACKET3_COPY_DATA`, `PACKET3_RELEASE_MEM`, `PACKET3_ACQUIRE_MEM`, `PACKET3_MAP_QUEUES`, and `PACKET3_UNMAP_QUEUES`.

## Control Flow
There is no runtime control flow. Callers compose 32-bit PM4 words by invoking these macros while building ring buffers or indirect buffers. The macros encode packet header fields and command-specific payload fields.

## Dependencies
The macros assume `REG_SET` exists in the including translation unit for `PACKET2`. The rest of the file depends only on C preprocessor constants and standard integer arithmetic.

## Integration Points
This header integrates with AMDGPU graphics/compute ring emitters, MES/queue setup code, VM invalidation paths, and packet parsers that need Navi-family PM4 constants. It is a low-level contract with CP firmware and hardware packet decoding.

## Risks
The header has many overlapping aliases and version-specific fields, so using the wrong opcode or bit position can produce invalid GPU command streams. Several macros do not parenthesize every shifted expression uniformly, so callers should pass side-effect-free scalar expressions. Because this is a hardware ABI header, renumbering or removing values would be a broad compatibility break.

## Test/Build Signals
Build coverage comes from any AMDGPU object that includes the header and emits PM4 packets. Runtime signals are command processor hangs, invalid packet faults, VM faults, or ring test failures when encoded packets are consumed by hardware.
