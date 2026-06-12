# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_da14999f01c0_0001: lines 1-4514
- chunk_1023afc0c5cc_0002: lines 4515-5672

## Synthesized Findings

### chunk_da14999f01c0_0001 lines 1-4514

# Chunk Research: chunk_da14999f01c0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h`  
Line range: 1-4514

## Scope and Purpose

This chunk is the first 4514 lines of AMDGPU's generated/open SDMA v6.0.0 packet definition header. It exposes preprocessor constants and bitfield-packing macros used by the SDMA v6/v7 driver code to build 32-bit packet dwords for ring writes and indirect buffers. There are no C functions, structs, global variables, or executable statements in this range.

The chunk starts with the MIT-style AMD copyright block and include guard, defines SDMA opcode and subopcode numeric values, defines shared GCR and DCC helper macros, and then defines packet-specific field encoders for most copy, write, PTE/PDE, synchronization, register, fill, and polling packet formats. The requested range ends inside the `SDMA_PKT_POLL_REGMEM` section at the `ADDR_LO` word comment, before the address/data/mask/retry field macros for that packet.

## APIs

The API surface is entirely macro-based:

- Opcode constants: `SDMA_OP_NOP`, `SDMA_OP_COPY`, `SDMA_OP_WRITE`, `SDMA_OP_INDIRECT`, `SDMA_OP_FENCE`, `SDMA_OP_TRAP`, `SDMA_OP_SEM`, `SDMA_OP_POLL_REGMEM`, `SDMA_OP_COND_EXE`, `SDMA_OP_ATOMIC`, `SDMA_OP_CONST_FILL`, `SDMA_OP_PTEPDE`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_SRBM_WRITE`, `SDMA_OP_PRE_EXE`, `SDMA_OP_GPUVM_INV`, `SDMA_OP_GCR_REQ`, and `SDMA_OP_DUMMY_TRAP`.
- Subopcode constants for timestamp, copy, write, PTE/PDE, memory increment, multi-fill, poll/write/verify, and VM invalidation packet variants.
- AQL header constants: `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR`.
- GCR control helpers such as `SDMA_GCR_GL2_WB`, `SDMA_GCR_GL2_INV`, `SDMA_GCR_GL1_INV`, `SDMA_GCR_GLI_INV(x)`, and range/sequence helpers.
- DCC metadata helpers such as `SDMA_DCC_DATA_FORMAT(x)`, `SDMA_DCC_NUM_TYPE(x)`, `SDMA_DCC_READ_CM(x)`, `SDMA_DCC_WRITE_CM(x)`, `SDMA_DCC_MAX_COM(x)`, and `SDMA_DCC_MAX_UCOM(x)`.
- Packet field helpers following a consistent generated naming scheme:
  `SDMA_PKT_<PACKET>_<WORD>_<FIELD>_offset`, `_mask`, `_shift`, and a value-packing macro `SDMA_PKT_<PACKET>_<WORD>_<FIELD>(x)`.

All field-packing macros in this chunk use the same basic expression shape: mask the caller-provided value to the field width, then shift it to the field position. Callers are expected to combine multiple macros with bitwise OR and write the resulting dword to an SDMA ring or IB.

Packet sections defined in this chunk:

- Copy linear and variants: `SDMA_PKT_COPY_LINEAR`, `SDMA_PKT_COPY_LINEAR_BC`, `SDMA_PKT_COPY_DIRTY_PAGE`, `SDMA_PKT_COPY_PHYSICAL_LINEAR`, `SDMA_PKT_COPY_BROADCAST_LINEAR`.
- Linear subwindow variants: `SDMA_PKT_COPY_LINEAR_SUBWIN`, `SDMA_PKT_COPY_LINEAR_SUBWIN_LARGE`, `SDMA_PKT_COPY_LINEAR_SUBWIN_BC`.
- Tiled and broadcast copy variants: `SDMA_PKT_COPY_TILED`, `SDMA_PKT_COPY_TILED_BC`, `SDMA_PKT_COPY_L2T_BROADCAST`, `SDMA_PKT_COPY_T2T`, `SDMA_PKT_COPY_T2T_BC`, `SDMA_PKT_COPY_TILED_SUBWIN`, `SDMA_PKT_COPY_TILED_SUBWIN_BC`, `SDMA_PKT_COPY_STRUCT`.
- Write variants: `SDMA_PKT_WRITE_UNTILED`, `SDMA_PKT_WRITE_TILED`, `SDMA_PKT_WRITE_TILED_BC`, `SDMA_PKT_WRITE_INCR`.
- Page-table and register update packets: `SDMA_PKT_PTEPDE_COPY`, `SDMA_PKT_PTEPDE_COPY_BACKWARDS`, `SDMA_PKT_PTEPDE_RMW`, `SDMA_PKT_REGISTER_RMW`, `SDMA_PKT_SRBM_WRITE`.
- Execution/control/synchronization packets: `SDMA_PKT_INDIRECT`, `SDMA_PKT_SEMAPHORE`, `SDMA_PKT_MEM_INCR`, `SDMA_PKT_VM_INVALIDATION`, `SDMA_PKT_FENCE`, `SDMA_PKT_PRE_EXE`, `SDMA_PKT_COND_EXE`.
- Fill/polling packets started or completed here: `SDMA_PKT_CONSTANT_FILL`, `SDMA_PKT_DATA_FILL_MULTI`, and the beginning of `SDMA_PKT_POLL_REGMEM`.

## Control Flow

There is no runtime control flow in this header. The only compile-time flow is the include guard:

- `__SDMA_V6_0_0_PKT_OPEN_H_` prevents duplicate macro definitions when included more than once in a translation unit.
- The closing `#endif` is outside this chunk because the full file continues past line 4514.

The effective runtime flow is in consumers such as `sdma_v6_0.c` and `sdma_v7_0.c`. Those files use the macros to append packet dwords to SDMA rings in the exact packet order required by the hardware. For example, driver code writes a header dword with `SDMA_PKT_COPY_LINEAR_HEADER_OP(...)`, then writes packet payload dwords built from the corresponding address, count, control, and retry macros.

## State and Data Model

This chunk does not allocate or mutate C state. Its "state" is a compile-time namespace of constants that encode the SDMA packet ABI:

- Numeric op/subop values select hardware packet classes.
- Each packet section models a sequence of 32-bit dwords by naming word offsets (`HEADER`, `COUNT`, `PARAMETER`, `DW_3`, address words, etc.).
- Address fields are generally split into low/high 32-bit dwords or smaller aligned slices such as address bits `31_0`, `63_32`, or similar ranges.
- Copy/fill/write packets expose count fields with packet-specific widths and shifts. Some count fields are byte counts; others are element, dword, or packed counts depending on the packet type.
- Memory-routing/cache/security attributes appear repeatedly as fields such as `tmz`, `cpv`, `encrypt`, `sw`, `cache_policy`, `mtype`, `l2_policy`, `llc`, `gcc`, `sys`, `snoop`, `gpa`, `ha`, and `memlog_clr`.
- Tiled and subwindow packets encode geometry and layout state including `x`, `y`, `z`, width, height, depth, pitch, slice pitch, swizzle mode, dimension, mip level/count, element size, DCC fields, and broadcast destination addresses.
- Synchronization/control packets encode VMIDs, trap context, fence address/data, semaphore address/reference, indirect-buffer address/size, VM invalidation engine ids and acknowledgement bits, and conditional/pre-execution controls.

Because these macros are pure textual substitutions, the compiler does not enforce packet length, field compatibility, or whether a given field belongs to the op/subop combination being emitted. Correctness depends on the caller writing the expected dword sequence.

## Dependencies

Direct dependencies inside the chunk are minimal:

- Standard C preprocessing and integer constant expression support.
- No included headers are required by this header itself.
- No type names, functions, or symbols from other headers are referenced.

Visible repository consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`, which includes this header for SDMA 6.x packet emission.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c`, which also includes this header for SDMA 7.0 packet emission and locally adds an SDMA7-only constant-fill compression field.

These consumers combine this header with the broader AMDGPU driver infrastructure: `amdgpu_ring_write`, IB builders, VM invalidation paths, fence emission, polling waits, SRBM writes, firmware/ring setup, and device-generation-specific register headers. The packet macros here are therefore hardware ABI dependencies for the code paths that submit work to SDMA engines.

Related headers for other generations exist in the same directory, such as older `*_sdma_pkt_open.h` headers and later `sdma_v7_1_0_pkt_open.h`. Those files share the generated macro style but have generation-specific field layouts, widths, and packet availability.

## Risks and Edge Cases

The main risk is ABI drift. These macros encode hardware packet layouts directly; changing a mask, shift, or word offset can silently generate malformed command streams. Such errors may surface as GPU hangs, VM faults, bad copies, synchronization failures, or memory corruption rather than normal compile-time failures.

Several packet families have similar names but different layouts and count semantics. For example, base linear copy, broadcast copy, physical linear copy, dirty-page copy, block-compressed copy, and large subwindow copy each have different field widths and payload dword sequences. Reusing a macro from a similarly named packet in the wrong packet stream can produce a valid C expression but an invalid SDMA packet.

The header often uses a packet's generic header macros only for field placement, not necessarily for semantic packet identity. Consumers sometimes call `SDMA_PKT_COPY_LINEAR_HEADER_OP(...)` to place an opcode for non-copy packets because the `op` field occupies the same header bits. That is convenient but weakens readability and can hide packet-specific differences.

All field helpers mask input values rather than validating them. Overwide inputs are truncated silently. This is particularly risky for addresses, geometry, pitch/slice pitch, retry intervals, VMID fields, and count fields with non-obvious units or shifted encodings.

The macro expressions do not cast to a fixed unsigned type. In normal AMDGPU usage values are written as `uint32_t` dwords, but callers passing signed or wider expressions still rely on C integer promotion and truncation rules at the assignment/write site.

Security and memory routing bits are exposed as ordinary packet fields. Mis-setting `tmz`, `cpv`, `encrypt`, system/GPA/snoop flags, or cache policy fields can alter whether memory is treated as encrypted, coherent, host-visible, or GPU-local. Those consequences are determined by the SDMA hardware and surrounding driver policy, not by this header.

The requested chunk boundary is itself a risk for research completeness: line 4514 cuts the file in the middle of the `SDMA_PKT_POLL_REGMEM` packet section. Any analysis of polling packet payload layout must continue in the next chunk.

## Unresolved Cross-Chunk References

- `SDMA_PKT_POLL_REGMEM` begins at line 4468 and is incomplete at line 4514. The address, value, mask, retry count, interval, and any remaining fields are defined after this chunk.
- Later packet sections after this range define additional poll variants, atomics, timestamp packets, trap/dummy trap, GPUVM invalidation, GCR request, NOP, and AQL packet macros. Some opcode/subopcode constants introduced at the top of this chunk are only fully mapped to packet field macros after line 4514.
- The include guard closes after the requested range, so this chunk alone is not a complete standalone header.
- Consumer behavior in `sdma_v6_0.c` and `sdma_v7_0.c` depends on packet order and dword counts that are not expressed in this header. The exact call-site sequencing and any validation belong to those source files, not to this chunk.
- Generation-specific differences remain unresolved without comparing this header to adjacent SDMA packet headers. The chunk shows the v6.0.0/v7.0 shared macro ABI but not whether every field is valid for every ASIC that includes it.


### chunk_1023afc0c5cc_0002 lines 4515-5672

# Chunk Research: chunk_1023afc0c5cc_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h`
Line range: 4515-5672

## Scope

This chunk is the final portion of a generated SDMA v6.0.0 packet layout header. It contains no executable functions, structs, enums, or static state. Its public API is a set of preprocessor constants and builder macros that describe command packet dword offsets, masks, shifts, and `(x & mask) << shift` encoders for AMDGPU SDMA ring packets and AQL packets. The chunk also closes the header guard at line 5672.

The first lines continue an `SDMA_PKT_POLL_REGMEM` definition that began in the previous chunk, so the header word and at least part of that packet's earlier fields are out of range.

## APIs And Packet Definitions

The visible macros follow a strict naming pattern:

- `<PACKET>_<WORD>_<field>_offset` gives the dword index within the packet.
- `<PACKET>_<WORD>_<field>_mask` gives the unshifted field mask.
- `<PACKET>_<WORD>_<field>_shift` gives the bit position inside the dword.
- `<PACKET>_<WORD>_<FIELD>(x)` masks and shifts a caller-supplied value into its packet field position.

Visible packet families and fields:

- `SDMA_PKT_POLL_REGMEM` tail: address low/high dwords, comparison value, mask, and `DW5` polling interval/retry count fields. The packet header and lower line-range setup are outside this chunk.
- `SDMA_PKT_POLL_REG_WRITE_MEM`: header fields `op`, `sub_op`, `cache_policy`, and `cpv`; a 30-bit source register/address field at bits 31:2; and 64-bit destination memory address split into low/high dwords.
- `SDMA_PKT_POLL_DBIT_WRITE_MEM`: header fields `op`, `sub_op`, `ea`, `cache_policy`, and `cpv`; destination memory address; start page at bits 31:4; and page count.
- `SDMA_PKT_POLL_MEM_VERIFY`: header fields `op`, `sub_op`, `cache_policy`, `cpv`, and `mode`; pattern; two comparison address ranges (`cmp0` and `cmp1`, each start/end low/high); record address low/high; and reserved dword 12.
- `SDMA_PKT_ATOMIC`: header fields `op`, `loop`, `tmz`, `cache_policy`, `cpv`, and `atomic_op`; target address low/high; source data low/high; compare data low/high; and loop interval.
- `SDMA_PKT_TIMESTAMP_SET`, `SDMA_PKT_TIMESTAMP_GET`, and `SDMA_PKT_TIMESTAMP_GET_GLOBAL`: timestamp set/get packet macros. Set carries a 64-bit initial value. Get and get-global carry cache policy bits plus a write-back address split as `write_addr_31_3` and `write_addr_63_32`, implying 8-byte alignment in the low dword macro.
- `SDMA_PKT_TRAP` and `SDMA_PKT_DUMMY_TRAP`: header `op`/`sub_op` and a 28-bit interrupt context dword.
- `SDMA_PKT_GPUVM_INV`: VM invalidation header plus payload fields for per-VMID invalidation request bits, flush type, L2/L1 page table selectors, protection fault status clear, request logging, 4 KiB mode, page VA bits 42:12, and page VA bits 47:43.
- `SDMA_PKT_GCR_REQ`: GCR request header plus base and limit VA ranges, split across payload dwords, GCR control bits split across payload 2 and 3, and a VMID field.
- `SDMA_PKT_NOP`: header `op`, `sub_op`, and `count`, plus one data dword macro. The full variable-length interpretation of `count` is not represented in code here.
- `SDMA_AQL_PKT_HEADER`: generic AQL header field encoders for `format`, `barrier`, acquire/release fence scopes, reserved bits, `op`, `subop`, and `cpv`.
- `SDMA_AQL_PKT_COPY_LINEAR`: 16-dword AQL linear copy packet: AQL-style header, reserved dword 1, return address, byte/count field, parameter dword for source/destination swizzle/cache policy, source and destination 64-bit addresses, reserved dwords 10-13, and a completion signal address.
- `SDMA_AQL_PKT_BARRIER_OR`: 16-dword AQL barrier packet: AQL-style header, reserved dword 1, five dependent 64-bit addresses, per-dependent-address cache policy fields packed into dword 12, reserved dword 13, and completion signal address.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is packet construction by consumers: callers combine selected header field macros with address/count/payload macros into sequential command dwords, then submit those dwords to the SDMA engine through code elsewhere in the AMDGPU driver. The macro names encode packet layout order through their `_offset` values.

The important implicit control flow is hardware-side:

- Poll packets wait on or verify register/memory state before writing or recording results.
- Atomic packets may loop according to the `loop` bit and `loop_interval`.
- Timestamp packets either initialize or write SDMA timer values to memory.
- Trap packets signal interrupt/context events.
- GPUVM/GCR packets trigger invalidation/cache-control behavior for VM address ranges.
- AQL copy and barrier packets carry completion signal addresses for queue synchronization.

Those behaviors are not implemented here; this header only exposes bit encoders for the firmware/hardware packet ABI.

## State And Data Model

This chunk defines no C objects and owns no mutable state. State is represented only as encoded bitfields inside SDMA command packets.

Notable state-bearing fields:

- Address state is frequently split into 32-bit low/high macros. Some low fields encode aligned addresses by omitting low bits, such as `addr_31_2`, `addr_31_4`, and `write_addr_31_3`.
- Cache and coherence state appears through `cache_policy`, `l2_policy`, `llc_policy`, `cpv`, `tmz`, and AQL fence scope fields.
- VM invalidation state is encoded by VMID masks, flush type, page-table selector bits, fault-status clear, and virtual-address range components.
- AQL synchronization state is encoded by dependent address arrays and completion signal addresses.

The macros do not validate semantic constraints beyond truncating to the declared mask. Callers must supply properly aligned addresses, valid op/sub-op values, legal cache-policy values, and reserved fields when required by the hardware spec.

## Dependencies

The chunk depends on definitions earlier in the same header for packet opcode and sub-opcode constants such as `SDMA_OP_POLL_REGMEM`, `SDMA_OP_ATOMIC`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_TRAP`, `SDMA_OP_GPUVM_INV`, `SDMA_OP_GCR_REQ`, `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR`. These constants are not in this line range but are required for meaningful header construction.

Consumers are expected to include this header from AMDGPU SDMA packet-emission code. This chunk itself includes no other headers and uses no external functions or types.

## Risks

- The macros silently mask off high bits. Oversized counts, VMID masks, atomic opcodes, cache policies, or address fragments will be truncated rather than rejected.
- Alignment requirements are only implied by shifted low-address fields. Passing a byte address directly to fields like `addr_31_2`, `addr_31_4`, or `write_addr_31_3` without first shifting to the field representation could double-shift or corrupt the encoded address, depending on the consumer convention.
- Reserved fields have macros that can encode arbitrary values. Hardware may require zero for reserved dwords/bits; misuse can create forward-compatibility or command validation issues.
- The generated naming is verbose but mechanically similar. Copy/paste or generator errors would be hard to see in review, especially in repeated AQL header fields and dependent-address pairs.
- This chunk closes the header guard. Any missing continuation from previous chunks, or any extra definitions appended after line 5672, would change include behavior or expose definitions outside the guard.

## Unresolved Cross-Chunk References

- The beginning of `SDMA_PKT_POLL_REGMEM` is outside this chunk. Its header fields and any early packet fields must be resolved from the prior chunk before documenting the complete packet.
- Opcode/sub-opcode constant definitions are earlier in the file and are needed to map `HEADER_OP(x)` and `HEADER_SUB_OP(x)` values to named command types.
- Earlier chunks likely define the copy, write, indirect, fence, semaphore, PTE/PDE, constant-fill, SRBM write, pre-execute, and other SDMA packet families that share conventions with this tail chunk.
- Actual packet emission helpers in AMDGPU source files are outside this header. They determine whether callers pass raw addresses or pre-shifted address fragments to these macros, and whether reserved fields are always zeroed.
- The hardware/firmware specification is not present in this chunk, so semantic meanings of fields such as `cpv`, `ea`, `atomic_op`, `flush_type`, GCR control bits, and AQL fence scopes require cross-reference to earlier comments, other AMDGPU headers, or SDMA documentation.

