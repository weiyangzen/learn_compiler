# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bb7f8e1026f5_0001: lines 1-2604
- chunk_6f96b98b040c_0002: lines 2605-4535

## Synthesized Findings

### chunk_bb7f8e1026f5_0001 lines 1-2604

# Chunk Research: chunk_bb7f8e1026f5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h`
Line range: 1-2604

## Scope and Role

This chunk is the first 2604 lines of a generated AMDGPU VCN 2.6.0 register shift/mask header. It does not define executable code, structs, functions, or enums. Its API surface is a large set of preprocessor constants that encode bit positions (`__SHIFT`) and bit masks (`__MASK`) for VCN/UVD/JPEG hardware registers.

The header is guarded by `_vcn_2_6_0_SH_MASK_HEADER` and begins with the AMD permissive license. The visible register definitions cover the file guard plus the following address blocks: `uvd0_ecpudec`, `uvd0_jpegnpdec`, `uvd0_lmi_adpdec`, `uvd0_mmsch_dec`, `uvd0_uvd_jmi_dec`, `uvd0_uvd_jpeg_common_dec`, `uvd0_uvd_jpeg_common_sclk_dec`, `uvd0_uvd_jpeg_enc_dec`, `uvd0_uvd_jpeg_enc_sclk_dec`, and the beginning of `uvd0_uvd_jrbc_dec`.

The companion address/offset API is expected to come from `vcn_2_6_0_offset.h`. This chunk only describes how to pack and extract bitfields once a caller has selected the correct MMIO register address.

## Visible APIs

- Header guard macros: `_vcn_2_6_0_SH_MASK_HEADER` protects the generated register definitions from duplicate inclusion.
- Every visible register field is exposed as one or two C preprocessor constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Callers combine these with register addresses from the matching offset header and with AMDGPU register access helpers such as `RREG32`, `WREG32`, `RREG32_SOC15`, `WREG32_SOC15`, or packet builders in consumer code.
- `uvd0_ecpudec` exposes VCPU cache and non-cache window fields, VCPU control bits, trace/indirect access fields, and processor ID fields. Important control fields include `UVD_VCPU_CNTL__PMB_ED_ENABLE`, soft reset bits, `ABORT_REQ`, `CLK_EN`, trace muxing, JTAG, timeout disable, programmable timeout, and block reset.
- `uvd0_jpegnpdec` exposes JPEG decode ring, picture, interrupt, tier, output-buffer, tiling, address-mode, GPCOM, indexed-data, scratch, and soft-reset fields. This includes decode job availability/status/error bits, source width/height, chroma/422 format fields, table selectors, output pointers, GFX8/GFX10 tiling fields, and `UVD_JPEG_DEC_SOFT_RST`.
- `uvd0_lmi_adpdec` exposes a broad LMI memory-interface programming surface. Most registers are low/high halves of 64-bit BARs for decode, VCPU cache/non-cache, MIF surfaces, MMSCH non-cache regions, JPEG/JRBC memory paths, scaler paths, privacy/image-paste buffers, and atomic targets. It also exposes VMID selection, coherency, swapping, arbitration, urgent, clean/idle status, latency/performance counters, memory credits, indirect index/data access, and VCN RAS control.
- `uvd0_mmsch_dec` exposes MMSCH microcode/SRAM access, VF context/GPCOM address windows, mailbox data/response, interrupt status/ack, control/timeouts, non-cache mappings, processor-state diagnostics, GPUIOV scheduler blocks, command controls/status, busy/active-function state, VFID FIFO head/tail, and NACK state.
- `uvd0_uvd_jmi_dec` exposes JPEG memory-interface controls for decoder/encoder JRBC, JPEG, scaler, prefetch, drop controls, memory-check clamping and safe addresses, VMIDs, RAS controls, latency/performance counters, clean status, 64-bit BARs for JPEG/JRBC/read/write/preempt/fence/atomic paths, byte swapping, atomic controls, and secondary JPEG2 controls.
- `uvd0_uvd_jpeg_common_dec` exposes JPEG common reset status, system interrupt enable/status/ack, memory-check interrupt enable/status/ack, master interrupt state, interrupt-handler routing fields, and JRBBM arbitration drop controls.
- `uvd0_uvd_jpeg_common_sclk_dec` exposes JPEG clock-gating and memory low-power controls, clock activity status, atomic soft reset, and four performance-counter bank selectors/counters.
- `uvd0_uvd_jpeg_enc_dec` exposes JPEG encoder interrupt enable/status, encoder engine controls, and an encoder scratch register.
- `uvd0_uvd_jpeg_enc_sclk_dec` exposes JPEG encoder SPS/source format, dimensions, table loading, memory request priority, idle status, pitches, luma/chroma bases, GFX10 tiling/address configuration, GPCOM command/data, table data/index, encoder CGC, scratch, and soft reset.
- The visible part of `uvd0_uvd_jrbc_dec` exposes decoder JRBC ring write pointer, ring control, IB size, urgency, reference data, conditional-read timer, soft reset, status, ring read pointer, ring-buffer status, and the first field of IB-buffer status.

## Control Flow

This chunk has no runtime control flow. Its practical control flow is imposed by consumer drivers that:

1. Choose a register address from the matching VCN 2.6.0 offset header.
2. Construct a register value by shifting field values by `REGISTER__FIELD__SHIFT`.
3. Mask or preserve unrelated fields using `REGISTER__FIELD_MASK`.
4. Write the value to hardware or decode a register value read from hardware.

For example, the visible JRBC fields imply the usual ring-bringup sequence used by AMDGPU JPEG generations: set `RB_NO_FETCH`/`RB_RPTR_WR_EN`, program RB/IB addresses through LMI BAR registers, initialize read/write pointers, then clear `RB_NO_FETCH` when the ring may fetch commands. The sequence itself is not implemented in this header; only the bit layout needed by the sequence is visible.

Interrupt control follows the same generated pattern. Enable registers, status registers, and ack registers expose matching bit positions for JPEG decode, JPEG encode, JPEG common, memory-check, and JRBC conditions. Driver logic must decide when to enable, poll, acknowledge, or report these conditions.

Reset/power/clock flow is also descriptive only. The chunk provides reset request/status fields for VCPU, JPEG decode, JPEG encode, JRBC, common JPEG blocks, and atomic units, plus clock-gating control/status fields. Ordering, polling, and timeout policy must come from consumer code and hardware documentation.

## State and Data Model

- There is no C data state in this chunk. All state is represented implicitly as hardware register fields.
- The main field model is a strict naming convention: `REGISTER__FIELD__SHIFT` gives the least-significant bit position, and `REGISTER__FIELD_MASK` gives the full unshifted field mask in the 32-bit register.
- Many low/high BAR fields use full-width `0xFFFFFFFFL` masks and represent the lower or upper 32 bits of 64-bit GPU/MC addresses. Alignment is encoded by low-register masks where applicable, for example ring bases using low-bit byte offset or base fields.
- Ring and buffer pointers generally start at bit 4 with masks such as `0x3FFFFFF0L` or `0x007FFFF0L`, implying 16-byte alignment or command granularity constraints.
- VMID fields are typically 4-bit nibbles. Multi-VMID registers pack several VMIDs into one 32-bit word, such as VCPU cache VMIDs, MMSCH non-cache VMIDs, JPEG/JRBC VMIDs, and encoder JPEG VMIDs.
- Status and interrupt fields are mostly single-bit flags. Some status registers use groups for command status, active function ID/status, latency counters, FIFO pointers, clean/idle state, or error-high/error-low reporting.
- Several generated names contain hardware spelling quirks, such as `FUNCTINO_ID` in the MMSCH GPUIOV command-control fields. These names are part of the generated API and callers must use them exactly unless wrapper macros are added elsewhere.

## Dependencies

- This header depends on the C preprocessor and normal AMDGPU include ordering. It is not self-sufficient for register access because it lacks register addresses.
- The matching offset file `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h` supplies `mm...` or `reg...` offsets/base-index values for the fields described here.
- Consumer code usually depends on AMDGPU/SOC15 register helpers and packet encoders to read, write, or emit commands against these registers. In this repo, direct references to `vcn_2_6_0` were only found for this header and its offset companion, so the specific VCN 2.6.0 generated constants may be present as an ASIC register database rather than actively selected by current C files in this source snapshot.
- Semantics of fields such as coherency, urgent/stall, memory credits, RAS, prefetch, memory-check clamping, and clock gating depend on AMD hardware specifications outside this generated header.
- Adjacent generated VCN/JPEG headers and older JPEG driver code show the same macro style and likely consumption pattern, but this chunk itself does not identify a concrete VCN 2.6.0 driver implementation.

## Register Block Notes

- `uvd0_ecpudec` is centered on VCPU memory map and core control. It supports nine cache windows, two non-cache windows, VCPU control/reset/clock/trace bits, PRID, trace PC/data, and indirect register access.
- `uvd0_jpegnpdec` covers JPEG decode front-end and output programming: request enable, ring base/read/write/size, decode count, SPS picture format, interrupt enable/status, tier/table controls, output buffer pointers, pitch, tiling/address layout for GFX8 and GFX10, GPCOM command/data, indexed data access, scratch, and soft reset.
- `uvd0_lmi_adpdec` is the largest visible block. It maps many logical clients to 64-bit memory windows and exposes global LMI control/state. The block is security- and correctness-sensitive because it defines address windows, VMIDs, byte swapping, coherency, memory-credit, urgent/stall, and reset bits for VCPU, codec, MIF, JPEG, JRBC, MMSCH, and atomic clients.
- `uvd0_mmsch_dec` defines the micro scheduler programming surface, including microcode/SRAM address/data ports, VF context/GPCOM buffers, mailboxes, interrupts, GPUIOV command slots 0-2, busy/active function state, NACK status, and VFID FIFOs. It is likely consumed by virtualization and firmware scheduling paths.
- `uvd0_uvd_jmi_dec` bridges JPEG/JRBC clients to LMI memory. It defines arbitration, max-burst, swap, prefetch, clamping, safe-address, VMID, RAS, perf/latency, clean-status, atomic, and 64-bit BAR fields for decoder and encoder JPEG paths.
- `uvd0_uvd_jpeg_common_dec` and `uvd0_uvd_jpeg_common_sclk_dec` split common JPEG interrupt/reset/arbitration controls from SCLK/clock-gating/performance-bank controls.
- `uvd0_uvd_jpeg_enc_dec` and `uvd0_uvd_jpeg_enc_sclk_dec` define the JPEG encoder control plane, including interrupt/status, engine enable, source format/dimensions, quantization/Huffman table programming, idle status, source buffer bases, tiling, address mode, GPCOM, and encoder reset/clock-gating.
- `uvd0_uvd_jrbc_dec` begins the decoder JRBC ring block. The visible portion reaches only through `UVD_JRBC_IB_BUF_STATUS__IB_BUF_VALID__SHIFT`; the rest of the IB buffer status and subsequent JRBC/preemption fields continue after the requested range.

## Risks and Invariants

- These masks are hardware ABI constants. Any incorrect value can cause register programming to write the wrong bits, corrupt a GPU address, enable the wrong interrupt, select the wrong VMID, break reset sequencing, or make the firmware/ring appear hung.
- Callers must not use a mask from this header with an offset from a different ASIC generation unless the register layout is confirmed identical. The generated naming style is reused across VCN generations, but bit layouts and base indices can differ.
- Low/high BAR fields require correct 64-bit address splitting and alignment. Losing low alignment bits, swapping high/low halves, or programming an address under the wrong VMID can lead to invalid GPU memory access.
- Ring pointer fields are masked and shifted. Writing raw byte pointers without respecting the field mask/shift can truncate or misalign command pointers.
- Interrupt enable/status/ack fields often share similar names but are distinct registers. Accidentally writing a status mask to an enable register, or acknowledging the wrong bit, can lose interrupts or leave interrupt storms active.
- Reset and clock-gating status fields must be polled with hardware-defined ordering. The header lists bits but does not encode required delays, dependencies, or timeout behavior.
- Some masks reserve or expose broad fields such as `RFU`, full-width data fields, scratch registers, and table data. Consumers must preserve reserved bits unless hardware documentation says writes are safe.
- Memory-check clamping and safe-address fields are security-sensitive. Disabling clamping or programming an invalid safe address can turn memory-check faults into uncontrolled memory accesses.
- Generated macro names are part of the source contract. Typographical quirks in names should not be "fixed" in this header without regenerating all companion headers and updating users.

## Unresolved Cross-Chunk References

- The chunk ends in the middle of `uvd0_uvd_jrbc_dec`. `UVD_JRBC_IB_BUF_STATUS__IB_BUF_RD_ADDR`, `UVD_JRBC_IB_BUF_STATUS__IB_BUF_WR_ADDR`, `UVD_JRBC_IB_SIZE_UPDATE`, `UVD_JRBC_IB_COND_RD_TIMER`, `UVD_JRBC_IB_REF_DATA`, JPEG preemption command/status fields, and the encoder JRBC block begin after line 2604 and require later chunks.
- Later address blocks visible in the full file but outside this requested range include `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_pg_dec`, `uvd0_uvd_rbcdec`, and `uvd0_uvddec`.
- The `#endif` for `_vcn_2_6_0_SH_MASK_HEADER` is outside this range, so this chunk alone is not a syntactically complete header excerpt.
- Register offsets/base indices are not in this file; they must be resolved from `vcn_2_6_0_offset.h`.
- Runtime sequencing for VCPU boot, JPEG decode/encode initialization, MMSCH setup, JRBC ring operation, interrupt handling, power/clock management, RAS, and memory-check handling is not present in this generated mask header.


### chunk_6f96b98b040c_0002 lines 2605-4535

# Chunk Research: chunk_6f96b98b040c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h`
Line range: 2605-4535

## Scope

This chunk is the tail half of a generated AMD VCN 2.6.0 register shift/mask header. It contains 1,673 `#define` constants: 836 `__SHIFT` macros, 838 `_MASK` macros, and the closing include guard at line 4535. There are no functions, structs, enums, executable statements, or direct MMIO accesses in this range.

The chunk starts mid-register at the remaining `UVD_JRBC_IB_BUF_STATUS` masks from the prior address block, then covers the full `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_pg_dec`, and `uvd0_uvd_rbcdec` blocks. It then covers most or all of the `uvd0_uvddec` block through UVD status, reset, clock/power gating, VCPU/SUVD/system interrupt fields, ring-buffer programming, context/mailbox registers, MPEG2 helper registers, version, and general-purpose scratch registers.

## APIs And Data Defined

- The exported API surface is preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define field least-significant bit positions; `_MASK` values define already-positioned 32-bit masks with `L` suffixes.
- These constants are field metadata only. Register offsets are expected from the paired generated offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h`.
- The visible JRBC decode tail defines indirect-buffer status, size-update, conditional-read timer, reference data, JPEG preempt command/fence data, ring-buffer size, and scratch-field constants.
- `uvd0_uvd_jrbc_enc_dec` mirrors the JPEG ring-buffer/indirect-buffer command interface for encode-side JPEG work: write/read pointers, fetch control, urgent priority, ref data, conditional-read timers, soft reset/status bits, buffer status, preempt command, fence data, ring size, and scratch state.
- `uvd0_uvd_mpcdec` defines motion/picture controller fields for memory-controller swap selection across reference surfaces, luma/chroma search and hit counters, controller reset/perf/test/urgent bits, pitch, mux/ALU set selection, performance counters, and indirect index/data access.
- `uvd0_uvd_pg_dec` defines power-gating and dynamic-power-gating control/status fields: per-subblock PG FSM config/status, UVD/JPEG power status, harvesting disables, DPG LMA control/data/mask, pause request/ack bits, scratch registers, VCPU cache BAR/VMID metadata, page-fault status/clear bits, firmware version, DPG clock report, GFX address-config fields, general counters, deep-sleep controls, RAS poisoned-status bits, and RAS interrupt arbitration.
- `uvd0_uvd_rbcdec` defines ring-buffer controller command fields: IB size and remaining size, RB control, read/write pointers, VCPU access, firmware semaphore command/status/timeouts, urgent control, write-pointer polling, semaphore address fields, engine start controls, job start, buffer status, and byte-swap controls.
- `uvd0_uvddec` defines top-level decode/codec state: busy/status fields, encode-pipe busy bits, firmware power status, UVD control and reset fields, clock-gating gate/status/control fields for core and sub-UVD blocks, GPCOM mailboxes, VCPU/SUVD/encoder/system interrupt enable/status/ack/route fields, master interrupt enable, job/context identifiers, ring-buffer base/size/read/write pointers for multiple rings, output-ring pointers, IOV mailbox fields, RB arbitration, context indirect access, CXW interrupt IDs, MPEG2/DXVA helper fields, clock-switch handshake, version fields, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated data grouped by `// addressBlock:` comments and per-register comments.

Consumer control flow is indirect:

1. AMDGPU VCN code includes the matching VCN register offset and shift/mask headers for an ASIC generation.
2. Driver code selects the relevant VCN IP version and programs registers through `RREG32`, `WREG32`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, or related helper macros.
3. The constants in this chunk are ORed, cleared, shifted, or used as masks when composing register values for reset, ring setup, clock/power gating, interrupts, firmware messaging, semaphore operations, and status polling.
4. Hardware state changes only when a consumer writes a register named by the paired offset macro; this header by itself only supplies bit positions.

Repository searches show nearby VCN/UVD generations consuming same-named masks in `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c`, especially for `UVD_CGC_GATE`, `UVD_SUVD_CGC_GATE`, and `UVD_SOFT_RESET`. This exact `vcn_2_6_0` header had no direct textual includer visible in the searched tree slice, so it may be generated for table completeness or referenced through build/config paths not visible by simple include-name search.

## State And Data Effects

- The header owns no mutable state.
- Consuming code uses these constants to mutate VCN hardware state: command/ring pointers, indirect-buffer fetch controls, JPEG preemption/fence registers, MPC counters and muxing, DPG and PG FSM controls, page-fault status/clear bits, RAS status/ack bits, firmware semaphore state, engine start state, reset lines, clock-gating modes, interrupt enables/acks, firmware/driver messages, context IDs, and scratch registers.
- Several groups are paired enable/status/ack triplets with matching bit layouts: `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_STATUS`, `UVD_VCPU_INT_ACK`; `UVD_SUVD_INT_EN`, `UVD_SUVD_INT_STATUS`, `UVD_SUVD_INT_ACK`; and `UVD_SYS_INT_EN`, `UVD_SYS_INT_STATUS`, `UVD_SYS_INT_ACK`.
- Reset and clock-gating state is split across broad registers: `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_GATE`, `UVD_SUVD_CGC_STATUS`, and `UVD_SUVD_CGC_CTRL`.
- Ring state is represented both in JRBC/RBC-specific command blocks and in top-level ring-buffer base/size/read/write pointer sets for `UVD_RB_*`, `UVD_RB_*2`, `UVD_RB_*3`, `UVD_RB_*4`, and `UVD_OUT_RB_*`.
- Full-width `0xFFFFFFFFL` masks are common for payload, data, base-high, scratch, mailbox, context, and dummy fields. They are intentional register-field declarations, not local unbounded arithmetic.

## Dependencies

- The matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h` supplies register addresses. This chunk cannot program hardware without those offsets.
- Consumers depend on AMDGPU register-access helpers and SOC/IP mapping infrastructure to bind these generated names to actual VCN MMIO addresses.
- Field names overlap heavily with older UVD/VCN generations; same-named masks are used by VCN/UVD driver code for clock gating, reset, and interrupt programming. Correctness depends on building the intended ASIC-generation header set, not mixing shift/mask constants from another generation.
- Hardware semantics come from AMD's generated ASIC register database. Legal encodings, reset values, write-one-to-clear behavior, and status side effects are not encoded in this header.
- The include guard opened before this chunk and closes at line 4535. Any merge must preserve that guard relationship with earlier chunks.

## Risks And Invariants

- Numeric fidelity is the dominant invariant. A wrong shift or mask silently compiles while causing register writes to hit the wrong hardware bit.
- Shift/mask pairing must stay exact by register and field name. This chunk begins after the register comment and first shift for `UVD_JRBC_IB_BUF_STATUS`, so validation must include the preceding chunk.
- Several fields are clear/ack/status fields. Incorrect masks can leave stale page-fault, semaphore, RAS, VCPU, SUVD, or system-interrupt status pending, or accidentally clear neighboring status bits.
- Reset and clock-gating fields are high impact. Bad masks in `UVD_SOFT_RESET*`, `UVD_CGC_*`, or `UVD_SUVD_CGC_*` can leave subblocks held in reset, clocked off, or falsely reported active/inactive.
- Ring-buffer address and pointer masks enforce alignment, often shifting bases by 6 bits and pointers/sizes by 4 bits. Misusing full addresses without respecting these masks can corrupt ring setup.
- Repeated ring sets and repeated interrupt enable/status/ack groups invite copy/paste or generation drift. Consumers must use the register instance matching the ring or interrupt domain they intend to touch.
- Some repository code for neighboring generations references masks absent from this visible VCN 2.6.0 slice, such as `UVD_CGC_GATE__SCPU_MASK`; that is a cross-generation mismatch risk if common code assumes fields exist for every generated header.
- Manual edits are risky because this file is generated hardware ABI data. Regeneration from the ASIC database and comparison against offsets/specification is safer than hand patching.

## Unresolved Cross-Chunk References

- Lines before 2605 contain the file header, include guard opening, earlier address blocks, and the missing start of `UVD_JRBC_IB_BUF_STATUS`, including its register comment and `IB_BUF_VALID` shift.
- The paired offset definitions for every register in this chunk are outside this file in `vcn_2_6_0_offset.h`; this chunk cannot verify that every field group has a matching address macro.
- Runtime consumers for VCN 2.6.0 were not found by a direct include-name search. Cross-file research is needed to decide whether this generated header is actively used, indirectly included, or retained for completeness.
- Field encodings, reset defaults, access type, and write-one-to-clear behavior are not visible in the generated shift/mask header and require ASIC register documentation or generator metadata.
- This chunk ends with `#endif`, so there are no later in-file chunks for this source after line 4535; whole-file synthesis still needs earlier chunks to summarize complete file coverage.

