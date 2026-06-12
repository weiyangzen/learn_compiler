# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vid.h

## Purpose

This header collects VI-generation packet, register-offset, memory-type, display-offset, and command-processor bitfield constants. It gives AMDGPU and KFD code a shared vocabulary for constructing PM4 packets, interpreting command headers, programming SDMA/CRTC/DIG/AUD/HPD offsets, and describing queue, memory, and cache-control fields.

## Important APIs/Data Structures

- Register-offset constants define per-instance deltas for SDMA engines, CRTC blocks, DIG encoders, audio blocks, and HPD blocks.
- Queue selector macros such as `PIPEID(x)`, `MEID(x)`, `VMID(x)`, and `QUEUEID(x)` encode fields used in SRBM/GFX queue selection.
- Memory-type constants under `MC_SEQ_MISC0__MT__*` classify VRAM types such as GDDR, HBM, and DDR variants.
- PM4 helpers `CP_PACKET_GET_TYPE()`, `CP_PACKET_GET_COUNT()`, `CP_PACKET0_GET_REG()`, `CP_PACKET3_GET_OPCODE()`, `PACKET0()`, `PACKET2()`, `PACKET3()`, and `PACKET3_COMPUTE()` create or decode command processor packet headers.
- The large `PACKET3_*` opcode list and associated field macros describe command payloads for dispatch, drawing, register writes, events, waits, DMA, indirect buffers, acquire/release memory, queue registers, and atomic operations.

## Control Flow

- This file has no executable control flow. It is included by implementation files that build command streams or need VI register-layout constants.
- Command emitters use the packet macros to construct 32-bit PM4 words before writing them into an AMDGPU ring or indirect buffer.
- Register programming code combines base register definitions from generated headers with this file's instance offsets for repeated hardware blocks.
- Packet parsers or validators can use the `CP_PACKET_GET_*` macros to decode incoming command words.

## Dependencies

- The macro bodies rely on common AMDGPU bitfield helpers such as `REG_SET()` being available from surrounding includes.
- The constants are hardware ABI definitions for VI-era command processors and register maps; their values must match firmware and hardware expectations.
- Consumers are expected to include this from C files that already provide kernel integer types and AMDGPU register helpers.

## Integration Points

- `vi.c` includes this header for VI family constants and packet/register layout definitions.
- GFX, SDMA, KFD, and ring emitters can share these PM4 opcode and bitfield macros when targeting VI/CIK-style command processors.
- Userspace-visible behavior is indirect: ioctls that submit command buffers rely on kernel packet construction and validation using these constants.

## Risks

- These definitions encode hardware command ABI. A wrong opcode, shift, mask, or packet count calculation can produce invalid GPU command streams or hangs.
- Some macros perform shifts without strong type checking. Callers must pass already bounded field values or rely on the masks in the macro.
- The header is broad and easy to overuse for non-VI hardware. Consumers must ensure the target ASIC generation matches these packet/register definitions.
- Register-offset constants are not registers themselves; treating them as direct MMIO addresses would program the wrong location.

## Test/Build Signals

- Build signal: command emitters using `PACKET*` and `PACKET3_*` macros should compile cleanly with the AMDGPU helper macros in scope.
- Runtime signal: successful ring tests, command submission, VM updates, waits, events, and fences on VI-family GPUs indicate the packet encodings are usable.
- Failure signal: GPU scheduler timeouts, bad-opcode interrupts, or command processor hangs can point to malformed packet construction involving these constants.
