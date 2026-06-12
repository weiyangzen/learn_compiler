# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d176182c8133_0001: lines 1-2566
- chunk_56a908803e82_0002: lines 2567-5086
- chunk_20f8e1f977b4_0003: lines 5087-5530

## Synthesized Findings

### chunk_d176182c8133_0001 lines 1-2566

# Chunk Research: chunk_d176182c8133_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`
Line range: 1-2566

## Scope

This chunk is the opening slice of the generated AMDGPU VCN 3.0.0 shift/mask header. It starts with the AMD permissive license, opens the `_vcn_3_0_0_SH_MASK_HEADER` include guard, and defines register-field bit positions and masks for multiple VCN/UVD/JPEG address blocks.

The visible API surface is data-only C preprocessor content. There are no C functions, structs, enums, inline helpers, executable statements, local variables, or runtime branches. The chunk contains 2,125 `#define` lines: one include-guard macro, 1,068 `__SHIFT` field constants, and 1,056 `_MASK` constants. The 12 extra visible shifts are the final status fields of `UVD_SOFT_RESET`; their masks begin after the requested range.

## APIs And Register Groups

The exported symbols follow the generated AMD register-field convention:

- `REGISTER__FIELD__SHIFT` gives the bit position for a field.
- `REGISTER__FIELD_MASK` gives the mask for the same field.

Visible address blocks and major groups:

- Lines 25-417, `uvd0_mmsch_dec`: MMSCH microcode/SRAM address/data, VF SRAM/DB/context offsets, runstall/reset/interrupt control, VF VMIDs and context/GPCOM addresses, mailbox registers, non-cache window controls, last memory access diagnostics, IOV active function ID, scratch registers, repeated `MMSCH_GPUIOV_*` scheduler command/status/context groups for instances 0-2, VFID FIFO head/tail, NACK status, and VM busy status.
- Lines 418-651, `uvd0_jpegnpdec`: JPEG decode control, ring-buffer base/write/read/size registers, decode counters, SPS/restart timer data, interrupt enable/status, tier controls/status, output-buffer controls, pitch, GFX10 tiling/address configuration, address mode, output coordinates, GPCOM command/data, indexed data access, scratch, and decode soft reset.
- Lines 652-751, `uvd0_uvd_jpeg_enc_dec`: JPEG encode ECS valid-byte, interrupt enable/status, pixel control, restart markers, engine control, scalar destination info, Huffman and quant table control/readback, scaler chroma offsets/pitch, and scratch.
- Lines 752-857, `uvd0_uvd_jpeg_enc_sclk_dec`: JPEG encoder SPS/table sizing/control, memory request control, status, pitch, luma/chroma base registers, GFX10 tiling/address configuration, address mode, GPCOM command/data, table data/index, clock-gating control, scratch, and encoder soft reset.
- Lines 858-975, `uvd0_uvd_jrbc_dec`: JPEG decode JRBC ring and indirect-buffer write/read pointers, control, urgency, reference data, conditional-read timers, soft reset, status, buffer status, preemption command/fence data, ring size, and scratch.
- Lines 976-1093, `uvd0_uvd_jrbc_enc_dec`: encoder-side JRBC equivalents for ring/IB control, urgency, reference data, timers, soft reset, status, preemption, ring size, and scratch.
- Lines 1094-1643, `uvd0_uvd_jmi_dec`: JPEG memory-interface controls for decode, encode, JRBC, EJPEG, scaler, drop controls, memcheck clamping, VMID assignment, safe addresses, latency/performance counters, clean status, many 64-bit BAR low/high pairs for JPEG/JRBC/EJRBC/scaler/atomic paths, preempt VMIDs, swap controls, atomic controls, Huff fence, secondary JPEG2 controls, and JPEG2 prefetch control.
- Lines 1644-1863, `uvd0_uvd_jpeg_common_dec`: JPEG soft-reset status, system interrupt enable/status/ack, memcheck interrupt enable/status/ack, JPEG IOV active function ID, master interrupt enable, IH control, and JRBBM arbitration control.
- Lines 1864-1982, `uvd0_uvd_jpeg_common_sclk_dec`: JPEG clock-gating gate/control/status, common/decoder/second-decoder/encoder memory clock controls, secondary soft reset, and performance-bank configuration/select/count registers.
- Lines 1983-2420, `uvd0_uvd_pg_dec`: UVD power-gating FSM config/status, power status, PG indirect index/data, harvesting, JPEG power status, MC read/write spaces, DPG LMA controls, pause, scratch registers, free counter, VCPU cache BAR and VMID state, register filter, VCPU error-detection/report registers, PF status, firmware version, security violation report, MMSCH and atomic memory spaces, GFX10 address configuration, general-purpose counters, VCLK/DCLK deep-sleep controls, timestamp counter, `VCN_FEATURES`, and GPUIOV status.
- Lines 2421-2566, `uvd0_uvddec`: the start of the core UVD decode block, covering UVD status, encoder pipe busy bitmap, firmware power status, UVD control, and the beginning of `UVD_SOFT_RESET`.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control flow is the opening include guard:

- `#ifndef _vcn_3_0_0_SH_MASK_HEADER`
- `#define _vcn_3_0_0_SH_MASK_HEADER`

The matching `#endif` is outside this chunk. All other visible lines are generated comments or macro definitions.

Downstream control flow is indirect. Driver code includes this header with the matching offset header and expands field names through register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, read/modify/write helpers, and SOC15/MMIO access wrappers. Those consuming paths use these constants to decide which bits to set, clear, poll, or decode during VCN/JPEG initialization, reset, power management, ring setup, interrupt handling, virtualization, and diagnostics.

## State Model

This chunk has no mutable program state. It describes hardware state layouts for memory-mapped VCN/UVD/JPEG registers. State represented by the visible macros includes:

- MMSCH processor run/reset/lock state, microcode/SRAM windows, interrupt bits, VF mailbox and context/GPCOM state, and GPU IOV scheduler command/status context.
- JPEG decode and encode ring-buffer state, indirect-buffer state, preemption fences, engine resets, and interrupt status/ack bits.
- JPEG encoder tables, scalar/image base addresses, pitch/layout controls, and table/indexed data paths.
- JPEG memory-interface address, VMID, BAR, drop, memcheck, latency, atomic, prefetch, clean-status, and swap-control state.
- JPEG common interrupt routing, IH control, master interrupt enable, arbitration, clock-gating, memory-clock control, and performance-bank counters.
- UVD power-gating FSM state, harvested block status, dynamic power-gating local-memory aperture state, VCPU cache and register-filter state, error-detection ranges, security violation reports, firmware version, feature flags, GP counters, and timestamp registers.
- Core UVD decode status and busy/power/reset state at the end of the chunk.

The macros do not encode access permissions or side effects. Consumers must know from hardware documentation and driver context which fields are read-only, write-only, sticky, write-one-to-clear, reset-sensitive, or safe for read-modify-write.

## Dependencies And Integration

The direct compile-time dependency is the C preprocessor. This header does not include other files itself, but consumers normally pair it with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_offset.h`, which supplies the matching register offsets and base-index values.

Direct include sites visible in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c`

Those consumers include both `vcn_3_0_0_offset.h` and `vcn_3_0_0_sh_mask.h`. The field macros therefore form an ABI-like contract with AMDGPU register access infrastructure. Exact spelling matters because helpers often derive macro names by token pasting from register and field identifiers.

The `L` suffix on mask constants is part of the generated style. Callers still need care around full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L`, especially when values are promoted before shifting or masking.

## Risks And Invariants

- Generated register-map fidelity is the main invariant. A single wrong shift or mask can silently program or decode the wrong hardware bit.
- The header has no validation of caller-provided values. Callers must clamp or validate field values before shifting them into masked positions.
- Many groups are repeated by instance or path: `MMSCH_GPUIOV_*_0/1/2`, JRBC decode versus encode, JPEG decode versus encode, repeated 64-bit BAR low/high pairs, scratch registers, and interrupt enable/status/ack triples. Manual edits can introduce subtle inconsistency while still compiling.
- Several fields are status or acknowledgement bits, while nearby fields are controls. Similar names in `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` groups should not be treated as interchangeable write targets.
- `MMSCH_GPUIOV_CMD_CONTROL_*` contains generated field names spelled `FUNCTINO_ID` and `NEXT_FUNCTINO_ID`. These names are part of the macro contract; correcting the spelling locally would break token-based consumers unless all call sites and generated data are changed together.
- The visible shift/mask count is intentionally unbalanced in this slice because line 2566 ends inside `UVD_SOFT_RESET`. The missing masks for `IDCT_VCLK_RESET_STATUS` through `SRE_DCLK_RESET_STATUS` are cross-chunk, not necessarily absent from the file.
- The include guard opens but does not close in this chunk, so the slice is not a standalone compilable header.
- Hardware access semantics, reset values, legal values beyond mask width, and ordering requirements for power/reset/interrupt fields are not documented in this header.

## Unresolved Cross-Chunk References

- The `UVD_SOFT_RESET` register group is cut off at line 2566. The visible chunk includes all its shift macros and masks through `VCPU_VCLK_RESET_STATUS_MASK`; masks for the remaining reset-status fields begin in the next chunk.
- The rest of `uvd0_uvddec` is outside this range, including later core UVD clock-gating, GPCOM, VCPU interrupt, system interrupt, ring-buffer, context, decode surface, scratch, audio ring, and SUVD groups.
- Later address blocks such as VCPU/ECU, MPC, RBC, LMI, context-indirect, and the final include-guard close are outside this chunk.
- Actual register offsets and base-index definitions are outside this `*_sh_mask.h` slice and must be resolved from `vcn_3_0_0_offset.h`.
- Active driver usage of each field depends on `vcn_v3_0.c`, `jpeg_v3_0.c`, and shared AMDGPU register helper code outside this chunk.


### chunk_56a908803e82_0002 lines 2567-5086

# Chunk Research: chunk_56a908803e82_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`
Line range: 2567-5086

## Scope

This chunk is a generated-style AMD VCN 3.0.0 register shift/mask header slice. It exposes C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by driver code that reads or writes VCN/UVD hardware registers. There are no functions, types, data objects, branches, or runtime control flow in this chunk; the behavioral surface is the set of macro names and their literal bit encodings.

The chunk contains 2,142 `#define` lines and spans multiple register address blocks. It starts inside the existing `UVD_SOFT_RESET` register definition, continues through clock/reset, interrupt, ring buffer, VCPU, MPC, RBC, LMI, context-indirect, scratch, and memcheck fields, and ends inside the `UVD_MEMCHECK_SYS_INT_STAT` definition.

## API Surface

The exported API consists entirely of register field macros. Each register block follows a predictable pattern:

- `REGISTER__FIELD__SHIFT` names the least-significant bit index of a field.
- `REGISTER__FIELD_MASK` names the field mask to apply to the raw 32-bit register value.
- Single-field data registers often use a `DATA`, `BASE`, `BITS_31_0`, `BITS_63_32`, `RB_*`, or similar full-width field with `0xFFFFFFFFL`.
- Split 64-bit address registers appear as separate `_LOW` and `_HIGH` register macros, where low halves use `BITS_31_0` and high halves use `BITS_63_32`.

Major visible API groups:

- Reset and clock gating: trailing `UVD_SOFT_RESET` status masks, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_GATE`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_CTRL`, plus second status/gate sets near lines 3662-3729.
- General-purpose command and message registers: `UVD_GPCOM_VCPU_*`, `UVD_GPCOM_SYS_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, and `UVD_VCPU_INT_ROUTE`.
- Interrupt enable/status/ack families: `UVD_VCPU_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_EN/STATUS/ACK`, `UVD_ENC_VCPU_INT_EN/STATUS/ACK`, `UVD_MASTINT_EN`, `UVD_SYS_INT_EN/STATUS/ACK`, `UVD_VCPU_INT_*2`, `UVD_SUVD_INT_*2`, and memcheck interrupt groups at the end.
- Ring-buffer and context registers: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, `UVD_RB_RPTR`, `UVD_RB_WPTR`, replicated for RB2-RB4, output RB, audio RB, `UVD_RB_ARB_CTRL`, `UVD_CTX_INDEX`, and `UVD_CTX_DATA`.
- Decode/control compatibility registers: `UVD_CBUF_ID`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_TOP_CTRL`, MPEG2/MPRD/DXVA-related macros, and 24 `UVD_GP_SCRATCH*` registers.
- `uvd0_ecpudec` block: VCPU cache/non-cache offsets and sizes, VCPU control flags, trace registers, PRID, and indirect index/data access.
- `uvd0_uvd_mpcdec` block: MPC swap, luma/chroma search/hit state, mux/ALU configuration, pitch, perf counters, and MPC indirect index/data.
- `uvd0_uvd_rbcdec` block: RBC indirect buffer/ring buffer control, VCPU access, firmware semaphore control, urgent request controls, write-pointer polling, sema command/address/timeouts, job start, buffer status, and swap control.
- `uvd0_lmi_adpdec` block: many LMI 64-bit BAR low/high pairs for RE, IT, MP, CM, DB, DBW, IDCT, MPRD, MPC, RBC, LBSI, VCPU cache/non-cache, CENC, SRE, MIF surfaces, BSP/BSD planes, MMSCH non-cache windows, image-paste/privacy surfaces, reference luma, plus LMI control/status/perf/credit/prefetch/VMID/swap/urgent/latency macros.
- `uvdctxind` block: context-indirect clock-gating memory controls (`UVD_CGC_MEM_CTRL`, `UVD_CGC_CTRL2`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`), software scratch registers `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`, and `UVD_MEMCHECK_SYS_INT_EN` plus the beginning of `UVD_MEMCHECK_SYS_INT_STAT`.

## Control Flow

There is no executable control flow in this chunk. Driver control flow is external: C code will combine these masks, shift values into fields, poll status bits, and acknowledge interrupts by writing the corresponding ack masks. The header itself only supplies constant encodings.

The implied hardware workflows visible from naming are:

- Soft reset and reset-status observation for UVD, SUVD, UDEC, VCPU, MMSCH, LMI, MPRD, MPC, IDCT, MIF, LCM, RE, and SRE units.
- Clock-gating enable/status/configuration paths for core UVD blocks, SUVD codec sub-blocks, and memory light/deep/shutdown controls.
- Interrupt lifecycle paths with parallel enable, status, and ack registers for VCPU, SYS, SUVD, encoder-VCPU, and memcheck sources.
- Ring-buffer setup and producer/consumer pointer management for up to four command rings, output rings, and audio rings.
- RBC semaphore and job-start coordination through command, address, timeout, status, and control fields.
- LMI memory aperture programming with many low/high 64-bit BAR fields and VMID/coherency/swap/urgent controls.

## State Model

The chunk does not allocate state, but the macros map to stateful hardware registers:

- Reset state: mask constants distinguish reset request bits from reset status bits. The leading lines are only the tail of `UVD_SOFT_RESET` status masks.
- Clock/power state: CGC gate/status/control and memory LS/DS/SD fields represent clock gating and memory power state per hardware sub-block.
- Interrupt state: enable, pending status, route, and acknowledge macros define the bit-level contract for interrupt delivery and clearing.
- Queue state: ring base, size, read pointer, write pointer, arbiter, poll, and status fields describe command-buffer state shared by firmware, host driver, and hardware.
- Addressing state: LMI BAR low/high, VMID, coherency, swap, credit, urgent, latency, and prefetch fields describe how hardware units access GPU memory.
- Debug/scratch state: general-purpose scratch, software scratch, trace, perfmon, latency counters, version, and status fields expose diagnostic or firmware-driver mailbox state.

## Dependencies

This header depends on the companion VCN register offset header for actual register addresses, typically `vcn_3_0_0_offset.h`. This file only defines bit layout; call sites need the matching offset macro to target a register and these shift/mask macros to encode or decode fields.

Consumers are AMDGPU VCN/UVD driver code and generated register access helpers. They commonly use these macros with register read/write wrappers and bitfield helper idioms. The macro names are global preprocessor symbols guarded only by `_vcn_3_0_0_SH_MASK_HEADER`, so they must remain consistent with sibling ASIC generations and the matching offset header.

This chunk also depends on cross-register naming consistency:

- `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` groups rely on matching bit positions across enable/status/ack registers.
- `*_LOW` and `*_HIGH` BAR pairs rely on adjacent low/high programming by external code to form 64-bit addresses.
- `UVD_CGC_*`, `UVD_SUVD_CGC_*`, and `UVD_CGC_MEM_*` groups rely on matching hardware sub-block names across gate, status, and control registers.

## Risks

- The chunk boundaries split register definitions. Treating this chunk in isolation can make `UVD_SOFT_RESET` and `UVD_MEMCHECK_SYS_INT_STAT` look incomplete.
- Because this is a macro-only generated header, any typo or bit-position mismatch is compile-time invisible unless a consumer references the specific name or runtime hardware behavior fails.
- Duplicate-ish field naming across register families (`*_EN`, `*_INT`, `*_ACK`, `*_MASK`) increases the risk of using an enable mask where an ack/status mask was intended.
- Many fields cover privileged hardware controls such as resets, VMIDs, BARs, coherency, urgent/stall controls, and ring-buffer arbitration. Incorrect use can hang VCN, break firmware communication, corrupt command processing, or program the wrong memory aperture.
- Some names encode hardware generations or legacy UVD terminology inside a VCN 3.0.0 header. Consumers must include the correct ASIC-specific header, not rely on a same-named macro from another generation.
- The LMI section has many similar 64-bit BAR low/high pairs. Swapping `_LOW`/`_HIGH`, using the wrong surface pair, or missing a VMID/coherency companion setting is a likely integration error outside this file.

## Unresolved Cross-Chunk References

- Lines 2567-2578 are the trailing masks for `UVD_SOFT_RESET`. The corresponding `//UVD_SOFT_RESET` marker and all `__SHIFT` definitions begin before line 2567, so a complete report of that register needs the previous chunk.
- `UVD_MEMCHECK_SYS_INT_STAT` begins at line 5036 but is incomplete at line 5086. Remaining masks, and likely the following `UVD_MEMCHECK_SYS_INT_ACK` register, continue after this chunk and need the next chunk.
- The report cannot validate whether every field matches its address macro because register offsets are in the companion offset header and outside this requested line range.
- Runtime meaning for firmware mailbox values, GPCOM command payloads, ring-buffer protocols, semaphore command encodings, and scratch-register conventions is not defined in this mask header; it must be resolved from AMDGPU VCN driver code and firmware interface documentation.


### chunk_20f8e1f977b4_0003 lines 5087-5530

# Chunk Research: chunk_20f8e1f977b4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`
Line range: 5087-5530

## Scope

This chunk is the closing slice of the generated VCN 3.0.0 shift/mask header. It is data-only C preprocessor content: no structs, enums, functions, inline helpers, or executable statements are defined here.

The visible definitions cover the tail of `UVD_MEMCHECK_SYS_INT_STAT`, complete field definitions for `UVD_MEMCHECK_SYS_INT_ACK`, `UVD_MEMCHECK_VCPU_INT_EN`, `UVD_MEMCHECK_VCPU_INT_STAT`, `UVD_MEMCHECK_VCPU_INT_ACK`, `UVD_MEMCHECK2_SYS_INT_STAT`, `UVD_MEMCHECK2_SYS_INT_ACK`, `UVD_MEMCHECK2_VCPU_INT_STAT`, `UVD_MEMCHECK2_VCPU_INT_ACK`, and the final `UVD_IH_SEM_CTRL` register field block. The chunk ends with the file's closing `#endif`.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants provide bit positions inside a 32-bit MMIO register.
- `_MASK` constants provide the corresponding bit masks, with values expressed as long integer hex constants.
- The chunk starts mid-register at the last six masks for `UVD_MEMCHECK_SYS_INT_STAT`: `MIF_BSP1`, `SRE`, and `IT_RD` low/high error masks.
- `UVD_MEMCHECK_SYS_INT_ACK`, `UVD_MEMCHECK_VCPU_INT_STAT`, and `UVD_MEMCHECK_VCPU_INT_ACK` share the same 28-bit low/high field layout for RE, IT, MP, DB, DBW, CM, MIF_REF, VCPU, MIF_DBW, MIF_CM_COLOC, MIF_BSP0, MIF_BSP1, SRE, and IT_RD. The layout uses bits 0-25 and bits 30-31, leaving bits 26-29 unused in these visible blocks.
- `UVD_MEMCHECK_VCPU_INT_EN` exposes enable bits for both the first memcheck group and additional read/BSP/scaler/prefetch paths: RE through SRE at bits 0-12, IT_RD at bit 15, CM_RD through LBSI_RD at bits 16-21, then RBC_RD and MIF_BSP2/MIF_BSP3/MIF_SCLR/MIF_SCLR2/PREF at bits 24-29.
- `UVD_MEMCHECK2_SYS_INT_STAT` and `UVD_MEMCHECK2_SYS_INT_ACK` define a second system interrupt status/ack layout for CM_RD, DB_RD, MIF_RD, IDCT_RD, MPC_RD, LBSI_RD, RBC_RD, MIF_BSP2, MIF_BSP3, MIF_SCLR, MIF_SCLR2, and PREF low/high fields. In these system-level memcheck2 blocks, MIF_BSP2 starts at bit 22 and PREF occupies bits 30-31.
- `UVD_MEMCHECK2_VCPU_INT_STAT` and `UVD_MEMCHECK2_VCPU_INT_ACK` define a related VCPU-facing memcheck2 layout. Here MIF_BSP2 starts at bit 18 and PREF occupies bits 26-27, so the bit positions intentionally differ from the memcheck2 system-level blocks.
- `UVD_IH_SEM_CTRL` defines interrupt-handler/semaphore control fields: single-bit stall/status-clean fields at bits 0-3, `IH_VMID` in bits 4-7, `IH_USER_DATA` in bits 8-19, and `IH_RINGID` in bits 20-27.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by VCN/JPEG driver code through register read/modify/write helpers and token-pasting register-field helper macros.

The typical consuming flow is:

1. VCN 3.0 code includes `vcn_3_0_0_offset.h` and this matching `vcn_3_0_0_sh_mask.h`.
2. A caller reads or writes an indexed MMIO register using the offset macro from the offset header.
3. Field helper macros combine the shift and mask constants from this file to extract, clear, set, acknowledge, or enable specific interrupt/status bits.
4. The resulting value is written back to hardware or interpreted as VCN memory-check/interrupt state.

The status/ack pairs imply a hardware flow even though no code appears here: status fields report low/high memory-check errors, enable fields gate whether those errors signal through a VCPU path, and ack fields provide the bit positions used to clear or acknowledge the reported conditions.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to manipulate VCN MMIO register fields.
- Hardware state affected by consumers includes VCN/UVD memory-check interrupt status, interrupt acknowledgement, VCPU interrupt enable/status/ack state, and interrupt-handler semaphore routing metadata.
- The `*_STAT` masks are read-side state descriptions: consumers can test whether a specific low/high error condition is present.
- The `*_ACK` masks are write-side state descriptions: consumers can acknowledge specific error conditions by writing the correct bit pattern.
- The `*_INT_EN` masks are configuration state descriptions: consumers can enable or disable propagation of selected memory-check error classes.
- The `UVD_IH_SEM_CTRL` masks describe packed state for stall enables, clean-status flags, VMID, user data, and ring ID fields carried through the interrupt/semaphore path.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.c` includes this header for VCN 3.0 register-field definitions.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c` also includes this header for the JPEG block associated with VCN 3.0-era ASICs.
- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_offset.h`; this chunk provides bit positions and masks but not register addresses.
- Consumers depend on AMDGPU register access helpers and local field macros that combine offset, mask, and shift definitions into MMIO read/write/update operations.
- Neighbor VCN generated headers such as `vcn_2_6_0_sh_mask.h`, `vcn_4_0_0_sh_mask.h`, `vcn_4_0_3_sh_mask.h`, and later VCN versions expose similar register families, but their bit assignments are not automatically interchangeable with this VCN 3.0.0 contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently acknowledge, enable, disable, or test the wrong hardware interrupt bit while still compiling.
- Shift and mask pairs must remain consistent. For single-bit fields, each mask should equal `1 << shift`; for packed fields such as `IH_VMID`, `IH_USER_DATA`, and `IH_RINGID`, the mask width must match the documented bit range.
- The chunk begins in the middle of `UVD_MEMCHECK_SYS_INT_STAT`; line-local validators must account for the missing earlier shift and mask definitions from the prior chunk.
- Similar-looking status and ack blocks should not be blindly normalized. `UVD_MEMCHECK2_SYS_*` and `UVD_MEMCHECK2_VCPU_*` both describe CM_RD/DB_RD/MIF_RD/etc. fields, but MIF_BSP2 and later fields use different bit positions in the system and VCPU layouts.
- Several layouts intentionally leave bit gaps, such as bits 26-29 in the first memcheck status/ack blocks, bits 13-14 and 22-23 in `UVD_MEMCHECK_VCPU_INT_EN`, bits 12-15 and 18-21 in memcheck2 system blocks, and bits 12-15/28-31 in memcheck2 VCPU blocks. Gap-filling edits would likely corrupt the hardware contract.
- The macros use exact generated names. Token-pasting or explicit field helper users can break if suffixes like `LO_ERR`, `HI_ERR`, `LO_ACK`, `HI_ACK`, or `_ERR_EN` are renamed even when numeric values are preserved.
- Because this is a generated ASIC register header, manual edits are high risk unless backed by the authoritative register database or a documented hardware erratum.

## Unresolved Cross-Chunk References

- Earlier lines of `vcn_3_0_0_sh_mask.h` contain the license, include guard opening, address-block comments, all prior VCN field groups, and the beginning of `UVD_MEMCHECK_SYS_INT_STAT`; this chunk only sees its trailing masks.
- Register addresses for the visible field groups are outside this chunk in `vcn_3_0_0_offset.h`, including offsets for `ixUVD_MEMCHECK_*` and `ixUVD_IH_SEM_CTRL`.
- Runtime behavior is outside this header in VCN/JPEG implementation files and common AMDGPU MMIO helper code. This chunk alone cannot show which of these memcheck and IH semaphore fields are actively programmed on each ASIC.
- The authoritative source generator or hardware register database that explains reserved gaps and the different system-versus-VCPU memcheck2 layouts is not visible in this repository chunk.

