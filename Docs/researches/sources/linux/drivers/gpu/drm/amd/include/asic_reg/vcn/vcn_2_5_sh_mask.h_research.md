# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e81815aa5f72_0001: lines 1-2544
- chunk_b23cf5ba12c6_0002: lines 2545-3660

## Synthesized Findings

### chunk_e81815aa5f72_0001 lines 1-2544

# Chunk Research: chunk_e81815aa5f72_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h`
Line range: 1-2544

## Scope

This chunk is the opening slice of the generated VCN 2.5 shift/mask header. It starts with the AMD MIT-style license, opens the `_vcn_2_5_SH_MASK_HEADER` include guard, and defines C preprocessor constants for bitfield shifts and masks used by VCN/JPEG/MMSCH register programming.

The content is data-only preprocessor API. It contains no functions, structs, enums, inline helpers, executable statements, or runtime branches. The visible address blocks are:

- `uvd0_mmsch_dec`
- `uvd0_jpegnpdec`
- `uvd0_uvd_jpeg_enc_dec`
- `uvd0_uvd_jpeg_enc_sclk_dec`
- `uvd0_uvd_jrbc_dec`
- `uvd0_uvd_jrbc_enc_dec`
- `uvd0_uvd_jmi_dec`
- `uvd0_uvd_jpeg_common_dec`
- `uvd0_uvd_jpeg_common_sclk_dec`
- `uvd0_uvd_pg_dec`
- the beginning of `uvd0_uvddec`

The requested range ends inside the `UVD_RB_ARB_CTRL` register definition. Lines 2531-2539 contain all visible `UVD_RB_ARB_CTRL__*__SHIFT` definitions, but line 2544 stops after `UVD_RB_ARB_CTRL__RBC_DROP_MASK`; the remaining masks for the same register begin at line 2545, outside this chunk.

## APIs And Data Defined

- The public API surface is `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The one non-field define is the include guard macro `_vcn_2_5_SH_MASK_HEADER`.
- Within lines 1-2544, there are 2,135 `#define` lines: 1 include-guard define, 1,069 shift defines, and 1,065 mask defines. The four-shift/mask imbalance is caused by the chunk boundary splitting `UVD_RB_ARB_CTRL`.
- Field values are literal bit positions and bit masks, typically with `L` suffixes on masks, for example `MMSCH_UCODE_ADDR__UCODE_ADDR__SHIFT 0x2`, `MMSCH_UCODE_ADDR__UCODE_ADDR_MASK 0x00003FFCL`, `UVD_RB_BASE_LO__RB_BASE_LO__SHIFT 0x6`, and `UVD_RB_BASE_LO__RB_BASE_LO_MASK 0xFFFFFFC0L`.
- The macros are paired with register offset constants from `vcn_2_5_offset.h`, not with addresses inside this file.

Major visible register families include:

- MMSCH scheduler and SR-IOV mailbox/control fields: ucode/SRAM windows, VF context and GPCOM addresses, VF mailboxes, interrupt status/acknowledge, scratch registers, GPUIOV command/status blocks, VFID FIFO head/tail fields, VM busy status fields, and NACK status.
- JPEG decode fields: JPEG request/interrupt control, decode ring base/read/write pointers, ring size, decode scratch, pitch/UV pitch, GFX8/GFX10 tiling and address config, GPCOM command/data, address mode, and decode soft reset.
- JPEG encode fields: encode interrupt enable/status, engine control, status, pitch and luma/chroma base fields, GFX10 tiling/address config, GPCOM command/data, CGC control, scratch, and soft reset.
- JRBC decode and encode ring controller fields: ring write/read pointers, ring control, IB size/update/status, urgent controls, reference data, conditional-read timer/count/enable fields, soft reset, status, preempt commands, fence data, ring size, and scratch.
- JMI/LMI fields for JPEG and JRBC memory interfaces: control bits, VMID fields, 64-bit BAR low/high fields for read/write/preempt/ring/IB paths, swap controls, perf monitor controls/counts, and `UVD_JMI_CNTL`.
- JPEG common interrupt, clock, reset, and performance fields: soft reset status, system interrupt enable/status/ack, master interrupt enable, IH control, JRBBM arbitration, CGC gate/control/status, memory clock gating controls, soft reset 2, and perf bank configuration/event/counts.
- UVD power-gating and DPG fields: PG FSM config/status, power status, PG indirect index/data, harvesting, JPEG power status, DPG LMA control/data/mask, DPG pause, scratch registers, free counter, VCPU cache BAR/offset/VMID fields, PF status, address config, and generic counters.
- Early UVD decode-core fields: status, encoder pipe busy status, soft resets, MMSCH soft reset, UVD and SUVD clock gate/status/control fields, GPCOM VCPU/SYS command and data fields, VCPU interrupt enable/ack/route fields, encoder VCPU interrupts, master/system interrupts, job done/context/no-op fields, ring buffer base/size/read/write pointer fields for multiple rings, output ring fields, and the beginning of ring-buffer arbitration control.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly when C code uses them in register programming helpers.

The typical consuming flow is:

1. `vcn_v2_5.c` or `jpeg_v2_5.c` includes both `vcn/vcn_2_5_offset.h` and `vcn/vcn_2_5_sh_mask.h`.
2. Register access macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, `SOC15_WAIT_ON_RREG`, and `SOC15_REG_OFFSET` use the offset header to select a register address.
3. Field helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, or direct bitwise operations, use this shift/mask header to build, clear, test, and extract field values.
4. The resulting register values drive hardware state changes such as power gating, ring setup, interrupt routing, firmware communication, JPEG decode/encode setup, and VCN clock gating.

Because the definitions are preprocessor constants, mistakes compile cleanly in many cases but redirect or corrupt later register programming at runtime.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware register field layout. Consumers use them to mutate MMIO register state in VCN, JPEG, MMSCH, JRBC, JMI/LMI, DPG, interrupt, and clock-gating blocks.
- Visible fields cover state for firmware and scheduler mailboxes, SRAM/ucode windows, SR-IOV VF state, VMID assignment, decode/encode ring buffers, indirect buffers, preemption fences, memory BARs, tiling/address modes, interrupt enable/status/ack bits, power/clock gate bits, soft reset bits, performance counters, and idle/busy status bits.
- Shift/mask pairs are semantic units. A shift without the matching mask, or a mask with the wrong field width, changes how `REG_SET_FIELD`, `REG_GET_FIELD`, and manual bitwise code operate.
- Some masks use full 32-bit values such as `0xFFFFFFFFL`; these represent whole-register payload fields and should not be treated as suspicious merely because they are not narrow bitfields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.c` includes this header and uses visible fields for VCN 2.5 power, reset, ring, interrupt, MMSCH, and DPG programming.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c` includes this header and uses visible JPEG/JRBC/JMI fields for JPEG ring setup, clock gating, interrupt handling, harvesting checks, power status, tiling/address programming, and job completion polling.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_offset.h` is the required companion offset header. It supplies `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` constants for the same register names.
- SOC15 register access and field helpers are external dependencies, including `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, `SOC15_WAIT_ON_RREG`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- MMSCH command-buffer construction in `vcn_v2_5.c` also depends on `mmsch_v1_0.h` constants and helpers while using offsets and masks from this VCN register set.
- Interrupt source IDs come from `ivsrcid/vcn/irqsrcs_vcn_2_0.h`; the mask header defines register fields that enable, acknowledge, or route the corresponding hardware interrupt state.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A single wrong shift or mask can silently write the wrong bits in hardware registers.
- Field names are part of a token-pasting API. Renaming a register, field, `__SHIFT`, or `_MASK` suffix can break compile-time macro expansion even if the numeric value is unchanged.
- Shift and mask definitions must remain consistent with each other. For a narrow field, `(mask >> shift)` should match the field width expected by hardware and by `REG_SET_FIELD`/`REG_GET_FIELD`.
- Do not normalize spelling in generated names without auditing consumers. For example, names such as `FUNCTINO_ID` appear to preserve hardware database spelling and may be referenced literally.
- Interrupt enable/status/ack fields are easy to confuse because they share similar bit positions under different registers. Using an `*_ACK_MASK` where an `*_EN_MASK` is expected can acknowledge rather than enable an interrupt.
- Ring pointer/base/size fields are repeated across decode, encode, output, and numbered UVD rings. Copying one ring's field names into another ring path can compile but program the wrong queue.
- Clock-gating and soft-reset fields have high runtime impact. Incorrect masks in `UVD_CGC_*`, `UVD_SUVD_CGC_*`, `JPEG_CGC_*`, or `UVD_SOFT_RESET*` can leave hardware blocked, ungated, or reset unexpectedly.
- Power/DPG fields such as `UVD_POWER_STATUS`, `UVD_PGFSM_*`, and `UVD_DPG_PAUSE` are used in wait loops and state transitions. A wrong mask can cause timeouts or false readiness.
- The include guard opens in this chunk but closes after line 2544. This range is not a standalone compilable header slice.
- The requested range splits `UVD_RB_ARB_CTRL`. Chunk-local validators must allow the missing `RBC_DIS`, `FWOFLD_DROP`, `FWOFLD_DIS`, and `FAST_PATH_EN` masks to be supplied by the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2544 contain the remainder of `UVD_RB_ARB_CTRL` and additional VCN field definitions such as context index/data, CXW interrupt fields, VCPU controls, LMI controls/status, RBC ring controls, cache BARs, RAS status, and the closing `#endif`.
- Consumers in `vcn_v2_5.c` reference many registers whose masks are outside this chunk, including several LMI, RBC, VCPU, and RAS fields. Full behavioral coverage of VCN 2.5 requires later chunks of this same header.
- Absolute register addresses cannot be resolved from this chunk alone. They require `vcn_2_5_offset.h` plus SOC15 base-index/address logic.
- The authoritative generator or hardware register database is not present in this chunk, so unusual spellings, reserved gaps, repeated field shapes, and full-width masks cannot be independently validated here.
- The exact semantics of some field values, especially status encodings and command values, are defined by hardware/firmware contracts and consuming driver code rather than by this shift/mask header itself.


### chunk_b23cf5ba12c6_0002 lines 2545-3660

# Chunk Research: chunk_b23cf5ba12c6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h`  
Line range: 2545-3660

## Scope And Purpose

This chunk is the tail of the generated VCN 2.5 register field mask/shift header for AMD video hardware. It exports C preprocessor constants that describe bit positions and masks for UVD/VCN decode, command submission, LMI memory-interface, microcontroller, media DMA, and RAS status/control registers.

The range begins in the middle of the `UVD_RB_ARB_CTRL` mask group and ends at the file's `#endif`. It contains only comments and `#define` constants; there are no functions, structs, enums, runtime branches, or local variables.

## APIs And Generated Interfaces

The public API surface is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field low-bit position.
- `<REGISTER>__<FIELD>_MASK` gives the 32-bit bitmask for the field.

Major register groups visible in this chunk include:

- Front-end/context and scratch state: remaining `UVD_RB_ARB_CTRL` masks, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CXW_*`, `UVD_TOP_CTRL`, frame geometry placeholders (`UVD_YBASE`, `UVD_UVBASE`, `UVD_PITCH`, `UVD_WIDTH`, `UVD_HEIGHT`, `UVD_PICCOUNT`), `UVD_SCRATCH_NP`, `UVD_VERSION`, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.
- `uvd0_ecpudec`: VCPU cache and non-cache aperture offsets/sizes, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE`, and `UVD_VCPU_TRCE_RD`.
- `uvd0_uvd_mpcdec`: MPC memory-picture/cache controls and counters such as `UVD_MP_SWAP_CNTL`, luma/chroma search/hit counters, `UVD_MPC_CNTL`, pitch, mux/ALU selectors, and latency counters.
- `uvd0_uvd_rbcdec`: ring-buffer and indirect-buffer fields for `UVD_RBC_*`, semaphore command/address/timeout controls, `UVD_ENGINE_CNTL`, `UVD_JOB_START`, and `UVD_RBC_BUF_STATUS`.
- `uvd0_uvdgendec`: the visible `UVD_LCM_CGC_CNTRL` clock-gating control fields.
- `uvd0_lmi_adpdec`: 64-bit BAR low/high fields for RBC RB/IB, LBSI, VCPU cache/non-cache, and MMSCH non-cache apertures; VMID packing registers; LMI coherency, urgency, arbitration, latency, status, perfmon, RBC VMID, and memory credit fields.
- `uvd0_uvdnpdec`: media DMA command/status/control and encode/WIG pipeline busy bits under `MDM_DMA_*`, `MDM_ENC_PIPE_BUSY`, and `MDM_WIG_PIPE_BUSY`.
- `lmi_adp_indirect`: CRC readback registers `UVD_LMI_CRC0` through `UVD_LMI_CRC3`.
- VCN/JPEG 2.6.0 RAS additions appended to this VCN 2.5 header: `UVD_RAS_VCPU_VCODEC_STATUS`, `UVD_RAS_MMSCH_FATAL_ERROR`, `VCN_RAS_CNTL`, `UVD_VCPU_INT_EN__RASCNTL_VCPU_VCODEC_EN`, `UVD_SYS_INT_EN__RASCNTL_VCPU_VCODEC_EN_MASK`, and `UVD_RAS_JPEG0_STATUS`/`UVD_RAS_JPEG1_STATUS`.

Consumers normally combine these constants with AMD register access helpers such as `RREG32`, `WREG32`, `WREG32_P`, `RREG32_SOC15`, `WREG32_SOC15`, and field helper macros that derive mask/shift names from a register and field.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by driver code that includes this header and uses these constants to:

- Enable, reset, or halt VCPU/VPU blocks with `UVD_VCPU_CNTL` fields such as `CLK_EN`, `BLK_RST`, `ABORT_REQ`, `TIMEOUT_DIS`, and `PRB_TIMEOUT_VAL`.
- Program command submission through RBC ring-buffer and IB registers, including write/read pointers, polling, no-fetch/no-update modes, and VCPU access enablement.
- Configure semaphore waits/signals and timeout reporting by writing `UVD_SEMA_*` fields.
- Program LMI address windows, VMIDs, coherency, urgency, arbitration, status polling, and performance counters.
- Poll media DMA and encode/WIG busy masks before reset, shutdown, or power-gating transitions.
- Enable or rearm RAS poison/error interrupt signaling through the appended VCN/JPEG 2.6.0 RAS masks.

## State And Data Flow

This header owns no mutable software state. The state described here lives in hardware registers, and the data flow is from symbolic generated constants into MMIO register values:

- Address and aperture state is represented by offset/size masks for VCPU cache regions, VCPU non-cache regions, MMSCH non-cache regions, and paired 64-bit BAR low/high registers.
- Command processor state is represented by RBC RB/IB size, read/write pointer, pointer-polling, buffer-valid, and job-start fields.
- Synchronization state is represented by semaphore command, phase, VMID, address, enable, timeout counter, and timeout-status fields.
- Memory-interface policy/state is represented by LMI coherency enables, urgent/stall assertions, MC/UMC request credits, VMID selectors, latency counters, CRC selection/reset, and clean/idle status bits.
- VCPU and tracing state is represented by clock/reset/debug/JTAG/timeout controls, processor ID, trace PC, and trace data fields.
- Pipeline activity state is represented by `MDM_DMA_STATUS`, `MDM_ENC_PIPE_BUSY`, and `MDM_WIG_PIPE_BUSY` bitfields for DMA engines, encode stages, MIF reads/writes, BSP FIFOs, and LCM emptiness.
- RAS state is represented by poisoned virtual-function/physical-function status bits and RAS control bits for interrupt enable, PMI enable, rearm, stall, and readiness.

Many registers are full-width data, address, counter, or scratch fields with `0xFFFFFFFFL` masks. Others pack small VMID or selector fields in repeated 4-bit or 2-bit lanes.

## Dependencies

This chunk depends on the rest of `vcn_2_5_sh_mask.h` for the include guard, earlier address blocks, and the beginning of the first visible `UVD_RB_ARB_CTRL` group. It pairs with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_offset.h`, which defines the corresponding MMIO register offsets.

Known direct include consumers visible in the tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c`

The same generated macro names are also shared conceptually with other VCN/UVD generations. Searches show related masks such as `UVD_VCPU_CNTL__*`, `UVD_LMI_CTRL__*`, and `UVD_RBC_RB_CNTL__*` used across `vcn_v*` and older `uvd_v*` implementation files, so the semantics are part of a broad AMD video-driver register ABI even when this exact header is VCN 2.5-specific.

Runtime correctness depends on matching these mask/shift definitions to the exact ASIC register map, using the correct offset header, and preserving generated macro names expected by helper macros and driver code.

## Risks And Edge Cases

The chunk starts at line 2545 inside `UVD_RB_ARB_CTRL`: several shifts and earlier masks for that register are outside the requested range. A merged per-file report should avoid treating this chunk's first four masks as a complete register description.

The `#endif` at line 3660 closes the file include guard that was opened near the top of the file, outside this chunk. This chunk is the file tail, not a standalone header fragment.

The appended comments explicitly label several definitions as `VCN 2_6_0` or `JPEG 2_6_0` even though the file name is `vcn_2_5_sh_mask.h`. That is likely intentional compatibility/backport surface for RAS fields used by VCN 2.5-era code, but it is a cross-generation naming hazard for maintainers.

The masks are hardware ABI. Incorrect edits can break video firmware boot, ring-buffer submission, semaphore synchronization, address-window programming, VMID isolation, LMI coherency/urgency, power/reset sequencing, busy polling, or RAS interrupt handling.

Some fields are multi-bit selectors or counters rather than booleans, for example `UVD_MP_SWAP_CNTL` two-bit lanes, VMID packing fields, LMI credit fields, and timeout/count fields. Treating every mask as a single flag would misprogram registers.

Several registers use split 64-bit BAR low/high definitions. Callers must coordinate the low and high halves and use the matching offset macros from the offset header; this chunk does not define ordering or write sequencing requirements.

## Unresolved Cross-Chunk References

Earlier chunks contain the file header, include guard opening, previous address blocks, and the beginning of `UVD_RB_ARB_CTRL` including its shifts and first masks. The semantic context for the generic UVD top/scratch/frame-placeholder registers also begins before this chunk.

The actual `mm...` register offset macros are outside this file in `vcn_2_5_offset.h`; this chunk only gives field layout within registers.

The numeric meanings of encoded fields such as swap modes, semaphore request commands, engine start modes, VMID ownership, latency/perfmon selector values, LMI request modes, and RAS interrupt behavior are not defined here. They must be resolved from AMD hardware documentation or driver code such as `vcn_v2_5.c` and related VCN/JPEG generation files.

The visible VCN/JPEG 2.6.0 RAS additions require cross-checking with `vcn_2_6_0_sh_mask.h` and RAS handling code to determine why they are present in this VCN 2.5 header and which ASICs consume them.

