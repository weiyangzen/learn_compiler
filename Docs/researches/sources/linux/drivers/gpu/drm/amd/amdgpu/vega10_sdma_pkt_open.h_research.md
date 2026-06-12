# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vega10_sdma_pkt_open.h

## Purpose

`vega10_sdma_pkt_open.h` is a packet-format definition header for AMDGPU SDMA command streams on the Vega10-era SDMA packet ABI. It contains numeric operation/sub-operation IDs and bitfield-construction macros used by command emitters to assemble 32-bit SDMA packet words. The file has no executable control flow; its role is to encode hardware packet layout knowledge in C preprocessor constants.

## Important APIs/Data Structures

The public surface is entirely macro based:

- Top-level SDMA opcodes: `SDMA_OP_NOP`, `SDMA_OP_COPY`, `SDMA_OP_WRITE`, `SDMA_OP_INDIRECT`, `SDMA_OP_FENCE`, `SDMA_OP_TRAP`, `SDMA_OP_SEM`, `SDMA_OP_POLL_REGMEM`, `SDMA_OP_COND_EXE`, `SDMA_OP_ATOMIC`, `SDMA_OP_CONST_FILL`, `SDMA_OP_PTEPDE`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_SRBM_WRITE`, `SDMA_OP_PRE_EXE`, and `SDMA_OP_DUMMY_TRAP`.
- Sub-operation selectors for packet classes, including copy variants, timestamp variants, PTE/PDE operations, data-fill, and poll/write/verify operations.
- Generic header helpers `SDMA_PKT_HEADER_OP(x)` and `SDMA_PKT_HEADER_SUB_OP(x)`.
- Per-packet bitfield helpers following the pattern `SDMA_PKT_<PACKET>_<WORD>_<FIELD>(x)`, with companion `_offset`, `_mask`, and `_shift` constants.
- AQL packet helpers for `SDMA_AQL_PKT_HEADER`, `SDMA_AQL_PKT_COPY_LINEAR`, and `SDMA_AQL_PKT_BARRIER_OR`.

The file defines packet layouts for copy, write, PTE/PDE, synchronization, polling, atomic, timestamp, trap, NOP, and AQL command families. Address-bearing packets split 64-bit addresses into low/high dwords. Tiled and sub-window packet families expose many geometry and surface-layout fields such as swizzle, dimensions, pitch, slice pitch, element size, and tile metadata.

## Control Flow

There is no runtime flow in this header. Compile-time usage is:

1. A command emitter chooses an SDMA opcode and sub-opcode.
2. It ORs together macro-expanded bitfields for the packet header and later dwords.
3. It writes the resulting dwords into an SDMA ring buffer.
4. The SDMA engine decodes those dwords according to the hardware packet layout represented here.

Every helper masks the caller-provided value and shifts it into position. The macros do not validate semantic constraints, field ranges beyond the mask, address alignment, packet length, or valid combinations of packet fields.

## Dependencies

The header depends only on the C preprocessor and a conventional include guard. It does not include other headers. Its consumers are expected to provide normal integer types and to place the generated dwords into the correct SDMA ring context.

The definitions mirror SDMA hardware documentation and must stay consistent with the GPU family packet ABI. They are indirectly coupled to SDMA ring emitters, IB builders, fence/trap emitters, VM update code, copy/fill helpers, and any code that relies on these exact field positions.

## Integration Points

This file integrates with AMDGPU SDMA command construction:

- DMA copy paths can use linear, physical-linear, broadcast-linear, linear-subwindow, tiled, tiled-subwindow, tiled-to-tiled, and structured-copy packet helpers.
- Buffer write/fill paths can use untiled write, tiled write, incremental write, constant fill, and data-fill-multi packets.
- VM/page-table update paths can use PTE/PDE copy, copy-backwards, and read-modify-write packet layouts.
- Synchronization paths can use indirect-buffer, semaphore, fence, trap, dummy-trap, conditional-execute, pre-execute, poll-reg/mem, and poll/write/verify packets.
- Timestamp and atomic helpers support command-stream timing and memory atomic operations.
- AQL definitions provide packet headers and layouts for AQL copy and barrier operations.

Because the file is a header, its integration is through inclusion by SDMA implementation files rather than through linker-visible symbols.

## Risks

- Incorrect masks or shifts corrupt command packets and can cause GPU hangs, memory corruption, failed fences, or silent data movement errors.
- The macros truncate values to the field mask; callers may accidentally lose high bits without a compiler warning.
- Address fields are split manually by consumers, so endian, alignment, and high/low dword mistakes are possible outside this file.
- Tiled packet definitions have many interdependent fields; using a correct macro with incorrect layout metadata can still produce invalid hardware behavior.
- This header appears generated or specification-derived. Manual edits risk diverging from hardware documentation and related packet headers.
- There are no type checks because all APIs are preprocessor macros.

## Test/Build Signals

- Basic build signal: all SDMA consumers that include this header should compile without macro name or redefinition errors.
- Runtime validation signal: SDMA copy/fill, VM update, fence, semaphore, trap, timestamp, and poll paths should complete without GPU reset, timeout, or ring hang.
- Packet-level signal: command emitters should produce expected dword sequences for representative packets, especially linear copy, fence, poll-reg/mem, PTE/PDE, and tiled copy.
- Negative signal: failures may surface as fence timeouts, VM faults, SDMA ring timeouts, incorrect memory contents after copies/fills, or interrupt/trap handling anomalies after emitted packets execute.
