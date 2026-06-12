# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_535ce766f960_0001: lines 1-4600
- chunk_1fc4bd4ed9cb_0002: lines 4601-4886

## Synthesized Findings

### chunk_535ce766f960_0001 lines 1-4600

# Chunk Research: chunk_535ce766f960_0001

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h`
Line range: 1-4600

## Scope

This chunk is the first 4,600 lines of a generated-style AMDGPU Navi10 SDMA packet layout header. It contains preprocessor constants and field-packing macros only: no C functions, types, global storage, inline logic, or runtime branches are defined here.

The file starts with the MIT-style AMD copyright/license block and include guard `__NAVI10_SDMA_PKT_OPEN_H_`. The visible content defines SDMA opcode values, sub-opcode values, GCR control bit helpers, generic packet header helpers, and packet-specific macros that encode command processor packet fields into 32-bit dwords.

The chunk ends inside the `SDMA_AQL_PKT_COPY_LINEAR` packet definition. Line 4600 defines the `release_fence_scope` shift; line 4601 and later contain the corresponding field macro and the remaining AQL copy-linear fields, but those are outside the requested range.

## APIs And Macro Surface

The exposed API is a C preprocessor ABI used by SDMA v5 driver code to construct command packets. Each packet field generally has four macros:

- `<PACKET>_<WORD>_<field>_offset`: packet dword index.
- `<PACKET>_<WORD>_<field>_mask`: unshifted mask for the field value.
- `<PACKET>_<WORD>_<field>_shift`: bit shift within the dword.
- `<PACKET>_<WORD>_<FIELD>(x)`: expression that masks `x` and shifts it into position.

Top-level command constants define packet opcodes such as `SDMA_OP_NOP`, `SDMA_OP_COPY`, `SDMA_OP_WRITE`, `SDMA_OP_INDIRECT`, `SDMA_OP_FENCE`, `SDMA_OP_TRAP`, `SDMA_OP_SEM`, `SDMA_OP_POLL_REGMEM`, `SDMA_OP_COND_EXE`, `SDMA_OP_ATOMIC`, `SDMA_OP_CONST_FILL`, `SDMA_OP_PTEPDE`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_SRBM_WRITE`, `SDMA_OP_PRE_EXE`, `SDMA_OP_GPUVM_INV`, `SDMA_OP_GCR_REQ`, and `SDMA_OP_DUMMY_TRAP`. Sub-opcodes cover timestamp, copy, write, PTE/PDE, fill, poll, and VM invalidation variants.

Generic helpers `SDMA_PKT_HEADER_OP(x)` and `SDMA_PKT_HEADER_SUB_OP(x)` encode the common low-byte opcode and next-byte sub-opcode layout. AQL constants and helpers are separate: `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, `SDMA_OP_AQL_BARRIER_OR`, and the `SDMA_AQL_PKT_*` header field macros.

Packet families fully visible in this chunk include:

- Copy packets: `SDMA_PKT_COPY_LINEAR`, `COPY_LINEAR_BC`, `COPY_DIRTY_PAGE`, `COPY_PHYSICAL_LINEAR`, `COPY_BROADCAST_LINEAR`, `COPY_LINEAR_SUBWIN`, `COPY_LINEAR_SUBWIN_BC`, `COPY_TILED`, `COPY_TILED_BC`, `COPY_L2T_BROADCAST`, `COPY_T2T`, `COPY_T2T_BC`, `COPY_TILED_SUBWIN`, `COPY_TILED_SUBWIN_BC`, and `COPY_STRUCT`.
- Write packets: `SDMA_PKT_WRITE_UNTILED`, `WRITE_TILED`, `WRITE_TILED_BC`, and `WRITE_INCR`.
- Page table packets: `SDMA_PKT_PTEPDE_COPY`, `PTEPDE_COPY_BACKWARDS`, and `PTEPDE_RMW`.
- Control/synchronization packets: `SDMA_PKT_INDIRECT`, `SEMAPHORE`, `FENCE`, `SRBM_WRITE`, `PRE_EXE`, `COND_EXE`, `CONSTANT_FILL`, and `DATA_FILL_MULTI`.
- Polling and VM packets: `SDMA_PKT_POLL_REGMEM`, `POLL_REG_WRITE_MEM`, `POLL_DBIT_WRITE_MEM`, `POLL_MEM_VERIFY`, and `VM_INVALIDATION`.
- Cache, atomic, timestamp, and interrupt packets: `SDMA_PKT_ATOMIC`, `TIMESTAMP_SET`, `TIMESTAMP_GET`, `TIMESTAMP_GET_GLOBAL`, `TRAP`, `DUMMY_TRAP`, `GPUVM_INV`, `GCR_REQ`, and `NOP`.
- AQL packet header support: full `SDMA_AQL_PKT_HEADER` plus the beginning of `SDMA_AQL_PKT_COPY_LINEAR`.

Important field categories visible across these packet macros include 64-bit source/destination addresses split into `_LO` and `_HI` dwords, byte or dword counts, swizzle fields, memory types, L2 policy bits, snoop/system/GPA/GCC flags, VMID fields, polling functions and retry intervals, fence data, interrupt context, timestamp writeback addresses, GCR base/limit virtual address fields, and AQL fence-scope fields.

## Control Flow

There is no executable control flow in this chunk. Its effective flow is compile-time expansion:

1. SDMA driver code selects a packet opcode and optional sub-opcode.
2. It ORs together the relevant field macros to build each packet dword.
3. It writes the resulting dwords into an AMDGPU ring or indirect buffer.
4. SDMA firmware/hardware interprets those dwords according to this layout contract.

The macros do not validate packet sequencing, packet length, address alignment, count ranges beyond bit masking, or whether the selected fields match the chosen opcode/sub-opcode. Callers must emit the correct number of dwords in the correct order.

The main visible consumers are `sdma_v5_0.c` and `sdma_v5_2.c`, which include this header and use the macros in ring emit paths for conditional execution, indirect buffers, GCR requests, polling, fences, traps, write/copy operations, PTE/PDE updates, VM invalidation, NOP padding, and constant fills.

## State

This chunk stores no mutable runtime state. Its state is declarative hardware layout state:

- Numeric opcode and sub-opcode assignments.
- Bit positions and masks for SDMA packet fields.
- Dword offsets within each packet.
- Common GCR cache-control bit definitions.
- Header include-guard state for C preprocessing.

Because these constants directly encode the SDMA packet ABI, a change to a mask, shift, offset, or opcode value changes the command stream emitted by the driver. The macros mask inputs before shifting, so out-of-range caller values are truncated rather than rejected.

## Dependencies

The chunk depends primarily on the Navi10/SDMA v5 hardware packet specification. It has no `#include` dependencies of its own, but its macro names and bit layouts are consumed by AMDGPU SDMA implementation files.

Visible repository dependencies:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c` includes this header and uses these packet helpers for Navi10/Navi12/Navi14-era SDMA v5.0 paths.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c` includes the same header and uses the same packet helpers for SDMA v5.2 ASICs.
- Those consumers also depend on AMDGPU ring/IB helpers such as `amdgpu_ring_write`, `ib->ptr`, and packet-length accounting outside this header.

Hardware and firmware dependencies are implicit: the SDMA microcode and engine must interpret the opcode, sub-opcode, address, VMID, cache, and synchronization fields exactly as encoded here. The GCR helpers are especially tied to GPU cache invalidation/writeback behavior.

## Risks

- Incorrect masks, shifts, or offsets silently produce malformed command streams. The compiler cannot distinguish a semantically valid packet from a dword with fields in the wrong bit positions.
- The `FIELD(x)` helpers mask inputs, so invalid values may be truncated rather than failing fast. This can hide caller bugs in count, VMID, function, swizzle, address-fragment, or policy fields.
- Many packet families share similar names and fields but differ in subtle offsets, count masks, or extra flags. Copying macros between linear, tiled, broadcast, BC, sub-window, and T2T variants is high risk.
- Split 64-bit address helpers require callers to provide the correct low/high halves and respect alignment implied by fields such as `_31_2`, `_31_7`, page VA slices, or tile coordinates. This header does not enforce those constraints.
- Synchronization, polling, fence, VM invalidation, GPUVM invalidation, and GCR request packets can cause hangs or stale-memory behavior if a field is wrong while still compiling cleanly.
- The chunk boundary cuts through `SDMA_AQL_PKT_COPY_LINEAR`; any report or generator that treats lines 1-4600 as a complete header view will miss required AQL fields after line 4600.
- The file is likely generated from hardware packet descriptions. Manual edits risk diverging from generated sources or from sibling ASIC packet headers.

## Unresolved Cross-Chunk References

- `SDMA_AQL_PKT_COPY_LINEAR` continues after line 4600 with `RELEASE_FENCE_SCOPE(x)`, reserved dwords, return address, count, parameter, source/destination address, and completion signal fields.
- `SDMA_AQL_PKT_BARRIER_OR` starts later in the same file and is not visible in this requested range.
- The include guard closes at the end of the file, outside this chunk.
- Full behavioral meaning for opcode/sub-opcode combinations is in SDMA hardware documentation and in driver emission code such as `sdma_v5_0.c` and `sdma_v5_2.c`, not in this macro-only header.


### chunk_1fc4bd4ed9cb_0002 lines 4601-4886

# Chunk Research: chunk_1fc4bd4ed9cb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h`
Line range: 4601-4886

## Scope

This chunk is the end of the Navi10 open SDMA packet definition header. It starts in the middle of the `SDMA_AQL_PKT_COPY_LINEAR` packet macro block, covers the rest of that packet's word-field definitions, then defines the full visible `SDMA_AQL_PKT_BARRIER_OR` packet macro block before closing the include guard with `#endif /* __NAVI10_SDMA_PKT_OPEN_H_ */`.

The file is a generated-style C header of `#define` constants and field-pack helper macros. It contains no functions, structs, declarations, or executable code in this range.

## APIs And Data Defined

The chunk exports preprocessor constants for constructing AQL SDMA packet dwords:

- `SDMA_AQL_PKT_COPY_LINEAR_*` macros for a 16-dword copy-linear packet tail. Visible fields include header `release_fence_scope`, `reserved`, `op`, and `subop`; `reserved_dw1`; 64-bit `return_addr`; 22-bit `count`; `PARAMETER` fields `dst_sw` and `src_sw`; 64-bit source and destination addresses; reserved dwords 10-13; and 64-bit `completion_signal`.
- `SDMA_AQL_PKT_BARRIER_OR_*` macros for a 16-dword barrier-or packet. Visible fields include header `format`, `barrier`, `acquire_fence_scope`, `release_fence_scope`, `reserved`, `op`, and `subop`; `reserved_dw1`; five 64-bit dependent addresses at dwords 2-11; reserved dwords 12-13; and 64-bit `completion_signal`.
- Each field has the same generated macro quartet pattern: `<field>_offset`, `<field>_mask`, `<field>_shift`, and an uppercase packing macro that masks `x` and shifts it into place.

Important packet layout details visible here:

- Both packet families use header word offset 0 and completion signal low/high at offsets 14 and 15.
- `COPY_LINEAR` uses offsets 2-3 for `return_addr`, offset 4 for `count`, offset 5 for `src_sw`/`dst_sw`, offsets 6-9 for source/destination addresses, and offsets 10-13 as reserved dwords.
- `BARRIER_OR` uses offsets 2-11 for five dependent 64-bit addresses, then offsets 12-13 as reserved dwords.
- Header field masks are narrow and shifted into the low command header word: `format` mask `0x000000FF` at shift 0, `barrier` mask `0x00000001` at shift 8, fence scopes mask `0x00000003` at shifts 9 and 11, `reserved` mask `0x00000007` at shift 13, `op` mask `0x0000000F` at shift 16, and `subop` mask `0x00000007` at shift 20.

## Control Flow

There is no runtime control flow in this chunk. Consumers include the header, expand these macros during compilation, and write the resulting bitfields into SDMA packet buffers elsewhere.

The only preprocessor control-flow event in range is the final include-guard close at line 4886. Any code that depends on definitions after this line has no further content in this header.

## State And Data Effects

The macros have no storage and mutate no state by themselves. They encode constants and bit packing operations used by caller code that builds hardware packets.

State effects are indirect and occur only when external SDMA code uses these macros to fill command buffers. In that context, field values can determine packet type, fence semantics, copy size, source/destination addresses, dependent barrier addresses, and completion signal addresses. Incorrect macro values would become hardware-visible packet encoding errors.

## Dependencies

- The header's include guard and global opcode/subopcode constants are defined before this chunk; this range assumes those earlier definitions are present.
- `sdma_v5_0.c` and `sdma_v5_2.c` include `navi10_sdma_pkt_open.h` in this subtree, making these macros available to Navi10/SDMA v5 era driver code.
- The chunk uses only C preprocessor arithmetic and integer literals. It does not depend on Linux kernel types or helper functions.
- The macro names and layout mirror other AMD SDMA packet headers, such as `vega10_sdma_pkt_open.h`; newer SDMA headers may add fields such as CPV or cache policy that are not present in this Navi10 block.

## Risks And Invariants

- The chunk starts mid-packet. Lines before 4601 define earlier `COPY_LINEAR` header fields, including `format`, `barrier`, and `acquire_fence_scope`; a merged report must combine this chunk with the previous chunk to describe the whole packet.
- Packing macros do not validate overflow beyond applying field masks. Callers passing out-of-range values will silently truncate to the mask width.
- Address fields are split into low/high 32-bit words. Callers must supply the correct halves and ordering; these macros do not compose or decompose 64-bit addresses.
- Reserved-field macros allow nonzero values even for reserved dwords/bit ranges. Correct callers should normally write zero unless hardware documentation requires otherwise.
- Because these macros encode hardware packet ABI, changing masks, shifts, offsets, or macro names can break command submission without producing a compile error.
- The `COPY_LINEAR_COUNT_count_mask` is `0x003FFFFF`, so count values are limited to 22 bits by this encoding. Larger sizes require caller-side chunking or a different packet form outside this range.

## Unresolved Cross-Chunk References

- The beginning of `SDMA_AQL_PKT_COPY_LINEAR` is immediately before this chunk and is needed for the complete header-field set.
- The source of truth or generator for these packet layouts is not visible in the chunk.
- The exact runtime builders that use the AQL packet macros are outside this range; direct non-header references to these `SDMA_AQL_PKT_COPY_LINEAR_*` and `SDMA_AQL_PKT_BARRIER_OR_*` prefixes were not visible in the local `amdgpu` C files searched.
- Packet opcode/subopcode numeric constants such as `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR` are defined earlier in the same header, outside this range.
- Hardware semantics for the AQL `return_addr`, dependent addresses, fence scopes, and completion signal are not documented in this chunk and require adjacent driver code or AMD packet documentation.

