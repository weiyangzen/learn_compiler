# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_53a1565c2311_0001: lines 1-2603
- chunk_f5008992f57e_0002: lines 2604-5197
- chunk_2037b9f31d20_0003: lines 5198-7638
- chunk_d127641e1290_0004: lines 7639-10062
- chunk_0b7bd3c6ec26_0005: lines 10063-12437
- chunk_c34d57ce82f8_0006: lines 12438-14887
- chunk_9af7ffd0557b_0007: lines 14888-17391
- chunk_a1bc7668e1a5_0008: lines 17392-19845
- chunk_27ac85362094_0009: lines 19846-22343
- chunk_ec42b3e31784_0010: lines 22344-24800
- chunk_cc468cf376a9_0011: lines 24801-27320
- chunk_e83f9db18c8e_0012: lines 27321-29925
- chunk_4de4ad361533_0013: lines 29926-32535
- chunk_716193857929_0014: lines 32536-35051
- chunk_0cbc6bd08f51_0015: lines 35052-37358
- chunk_87f03f6056d8_0016: lines 37359-39673
- chunk_3d21e57625af_0017: lines 39674-42355
- chunk_8a9ab04937bf_0018: lines 42356-44165

## Synthesized Findings

### chunk_53a1565c2311_0001 lines 1-2603

# Chunk Research: chunk_53a1565c2311_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 1-2603

## Scope

This chunk is the opening slice of the generated GC 10.1.0 shader-mask header for AMDGPU register fields. It starts with the AMD MIT-style license, opens the `_gc_10_1_0_SH_MASK_HEADER` include guard, and defines bit shift/mask constants for the `gc_sdma0_sdma0dec` address block.

The range is preprocessor data only. It contains no functions, structs, enums, inline helpers, branches, loops, or mutable C state. The visible register-field API covers the early SDMA0 engine-level control/status fields, UTCL1/XNACK/page fault related fields, SDMA performance counters, interrupt/IOV logs, and complete queue-context field layouts for `SDMA0_GFX`, `SDMA0_PAGE`, and `SDMA0_RLC0` through most of `SDMA0_RLC6`. The chunk ends inside the `SDMA0_RLC7_RB_CNTL` register group after several `__SHIFT` definitions and before the matching masks.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The chunk contains 2,115 visible `#define` lines: 1 include-guard macro, 1,059 `__SHIFT` field-position macros, and 1,055 `_MASK` field-mask macros. The mask/shift imbalance is expected in this chunk because line 2603 cuts off mid-register at `SDMA0_RLC7_RB_CNTL`.
- Most values are 32-bit hexadecimal constants with an `L` suffix for masks, for example `SDMA0_GFX_RB_CNTL__RB_ENABLE_MASK 0x00000001L` and `SDMA0_RLC6_MIDCMD_CNTL__ALLOW_PREEMPT_MASK 0x00000100L`.
- Register comments such as `//SDMA0_GFX_RB_CNTL` group the following shift/mask macros. The file does not define register offsets; offsets are in the paired `gc_10_1_0_offset.h`.
- Some register comments intentionally have no visible field macros in this range, such as `SDMA0_GPU_IOV_VIOLATION_LOG`, `SDMA0_GFX_DOORBELL_LOG`, `SDMA0_PAGE_DOORBELL_LOG`, and the RLC doorbell-log comments. Those may be reserved/log registers or may be represented only by offsets/defaults in companion generated headers.

Major visible field families include:

- SDMA0 global controls: decode start, power-gating context, SDMA power/clock control, trap/interrupt enables, context switch/preempt controls, clock gating/chicken bits, memory power timing, and SDMA version/ID fields.
- Status and diagnostics: `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, EDC counters and clear bits, F32 control/counter, freeze/preempt status, atomic-return interrupt control, `SDMA0_INT_STATUS`, and GPU IOV violation-log fields.
- Addressing and memory layout: `SDMA0_GB_ADDR_CONFIG`, readback config, HBM page size, physical address low/high fields, tiling/hash configuration, hole address low/high fields, and aligned address fields where low bits are masked off.
- UTCL1 and VM fault handling: `SDMA0_UTCL1_CNTL`, watermarks, read/write status banks, invalidation registers, read/write XNACK registers, timeout fields, and page-fault address/status fields.
- Performance monitoring and credits: phase quantum registers, relaxed-ordering LUT, credit controls, perfmon control, perf counter select/result pairs, tag-delay range, and TLBI/GCR credit fields.
- SDMA queue-context templates: `SDMA0_GFX_*`, `SDMA0_PAGE_*`, and `SDMA0_RLC0_*` through `SDMA0_RLC6_*` expose repeated ring-buffer, indirect-buffer, doorbell, context-status, watermark, CSA, preempt, AQL, minor-pointer-update, and mid-command data/control fields.

## Control Flow

There is no runtime control flow inside this chunk. These macros influence control flow indirectly through AMDGPU and AMDKFD code that reads, writes, and updates MMIO registers.

The typical consuming flow is:

1. A GC 10.1.0 source file includes `gc/gc_10_1_0_offset.h` and this `gc/gc_10_1_0_sh_mask.h`.
2. Driver code selects an MMIO register offset such as `mmSDMA0_GFX_RB_CNTL` from the offset header.
3. It uses the field macros in this header to compose or extract bitfields, commonly with expressions shaped like `(value << REGISTER__FIELD__SHIFT) & REGISTER__FIELD_MASK`, `REG_SET_FIELD`, or `REG_GET_FIELD`.
4. The resulting value is written to or read from the hardware through AMDGPU register access helpers.

This chunk therefore affects SDMA queue bring-up, queue halt/resume, VMID selection, ring size programming, writeback pointer setup, doorbell enable/capture handling, preemption, AQL mode, performance counter setup, XNACK/UTCL1 behavior, and interrupt/status interpretation. A wrong mask or shift compiles cleanly but can direct the consuming driver to set or read the wrong hardware bit.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe hardware register field layout for SDMA0 and are compile-time data used by register access macros.
- Consumer-visible state includes SDMA power-gating state, clock-gating overrides, ring-buffer enable/size/swap/writeback settings, ring and IB base addresses, read/write pointers, doorbell offsets, context status bits, CSA addresses, preemption controls, AQL packet layout, mid-command save/restore data, performance counter selection/results, interrupt enables/status, UTCL1 invalidation and XNACK state, and EDC diagnostic counters.
- Several low-address fields have alignment encoded in the shift and mask, such as `*_ADDR_LO__ADDR__SHIFT 0x2` with `0xFFFFFFFCL` or `IB_BASE_LO__ADDR__SHIFT 0x5` with `0xFFFFFFE0L`. Consumers must not treat these as full unshifted addresses.
- Queue-context families repeat the same shape across `GFX`, `PAGE`, and `RLCn` queues. This regularity is part of the generated API and is likely used by table-driven initialization paths.

## Dependencies

- Companion generated headers in the same directory provide the rest of the register contract: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h` for register offsets and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h` for reset/default values.
- Direct include consumers visible in this repository include `amdgpu/gfx_v10_0.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, and AMDKFD queue/MQD/packet manager files for v10 hardware.
- The macros depend on common AMDGPU register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, and MMIO read/write helpers. This header supplies only numeric field constants, not the helper implementations.
- Similar SDMA field definitions exist in neighboring generated headers for other ASIC/IP versions, such as `gc_10_3_0_sh_mask.h`, `sdma_4_4_0_sh_mask.h`, and `sdma0_4_2_sh_mask.h`. The matching GC 10.1.0 file must still be treated as the authoritative contract for this ASIC version.
- The generated mask names assume exact token-pasting compatibility with consumer code. Register and field spelling is a dependency, not just documentation.

## Risks And Invariants

- The central invariant is exact hardware-register-map fidelity. Changing a mask, shift, field name, or suffix can silently misprogram hardware or break token-pasting builds.
- Every complete field in a register normally has both a `__SHIFT` and a `_MASK` macro. Chunk-local validation must allow exceptions at line 2603 because `SDMA0_RLC7_RB_CNTL` starts here but its masks are outside the requested range.
- Mask and shift values must agree. For example a mask beginning at bit 12 must have the corresponding shift of `0xc`; mismatches would corrupt field packing/unpacking.
- Address fields with alignment shifts are easy to misuse. Writing raw byte addresses without applying the expected shift/mask convention can drop low bits or place high bits incorrectly.
- Queue families are highly repetitive. Copy/paste or generation errors between `GFX`, `PAGE`, and `RLC0`-`RLC6` would compile but bind a queue to the wrong field layout or omit queue-specific fields such as `SDMA0_GFX_CONTEXT_CNTL`.
- Full-width masks such as `0xFFFFFFFFL` are common and intentional for stream/data/counter/address fields. A validator should not flag them as overly broad without knowing the register semantics.
- Empty register comments may be intentional. The absence of masks for doorbell-log or violation-log comments in this chunk does not by itself prove a missing definition.
- The include guard opens in this chunk and closes far later in the 44,165-line file. This line range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The rest of `gc_10_1_0_sh_mask.h` after line 2603 contains the missing `SDMA0_RLC7_RB_CNTL` masks, the remainder of the RLC7 queue-context family, later SDMA and non-SDMA GC register fields, and the closing `#endif`.
- Whole-file API completeness cannot be established from this chunk because this is only the first slice of a much larger generated header.
- Register offsets and base indexes are not visible here and must be resolved from `gc_10_1_0_offset.h`.
- Default/reset values are not visible here and must be resolved from `gc_10_1_0_default.h`.
- The exact programming sequences that consume these masks are outside this chunk, primarily in AMDGPU GC/SDMA/GFXHUB and AMDKFD v10 queue-management sources.
- The upstream register database or generator that explains reserved fields, empty register comments, and ASIC-specific differences is not present in this chunk.


### chunk_f5008992f57e_0002 lines 2604-5197

# Chunk Research: chunk_f5008992f57e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 2604-5197

## Scope

This chunk is a generated AMD GPU register bitfield header segment for the GC 10.1.0 SDMA register space. It contains preprocessor constants only: each hardware register field is exposed as a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, structs, enums, or runtime statements in this range.

The line range starts inside `SDMA0_RLC7_RB_CNTL`, after the first few ring-buffer-control field shifts have already appeared in the previous chunk, then finishes inside `SDMA1_RLC6_IB_CNTL`, before the corresponding masks and following RLC6 indirect-buffer fields. Most of the chunk covers the `gc_sdma1_sdma1dec` address block plus one trailing SDMA0 RLC7 queue block.

## APIs Defined In This Chunk

The API surface is the macro namespace consumed by AMDGPU and AMDKFD register programming code. Names follow:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Callers combine these constants with register-offset headers and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, and `RREG32` outside this file.

### SDMA0 RLC7 Queue Tail

Lines 2604-2788 complete most of the SDMA0 RLC7 queue field contract:

- `SDMA0_RLC7_RB_CNTL` fields for read-pointer writeback swap/timer, ring privilege, VMID, and writeback-idle status are visible here; the chunk begins after the initial `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, and `RPTR_WRITEBACK_ENABLE` shifts.
- Ring buffer base/read/write pointer macros expose low and high address or offset registers: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, and `RB_WPTR_HI`.
- Write-pointer polling registers define enable, swap, F32 polling, polling frequency, idle poll count, and poll-address fields.
- Indirect-buffer registers define `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue control/status fields cover skip count, context status, doorbell enable/capture, write-pointer update failure/pending state, watermark limits, doorbell offset, context-save-area address, indirect-buffer sub-remaining size, preemption, dummy data, AQL packet control, minor pointer updates, and mid-command data/control registers.

### SDMA1 Global Decoder Block

Lines 2791-3615 begin `// addressBlock: gc_sdma1_sdma1dec` and define SDMA1-wide control, status, address translation, performance, and diagnostic bitfields:

- Power-management and clocking: `SDMA1_PG_CNTL`, `SDMA1_PG_CTX_LO`, `SDMA1_PG_CTX_HI`, `SDMA1_PG_CTX_CNTL`, `SDMA1_POWER_CNTL`, `SDMA1_CLK_CTRL`, and `SDMA1_POWER_CNTL_IDLE`.
- Main SDMA control: `SDMA1_CNTL` exposes trap, UTC L1, semaphore-wait interrupt, data/fence swap, mid-command preemption, page interrupt, channel performance counter, world-switch, auto context switch, context-empty interrupt, frozen interrupt, and IB-preempt interrupt bits.
- Engine tuning and workaround-style fields: `SDMA1_CHICKEN_BITS`, `SDMA1_CHICKEN_BITS_2`, `SDMA1_RD_BURST_CNTL`, `SDMA1_HBM_PAGE_CONFIG`, `SDMA1_BA_THRESHOLD`, `SDMA1_RELAX_ORDERING_LUT`, `SDMA1_CRD_CNTL`, `SDMA1_TLBI_GCR_CNTL`, `SDMA1_TILING_CONFIG`, and `SDMA1_HASH`.
- Address configuration and fetch state: `SDMA1_GB_ADDR_CONFIG`, `SDMA1_GB_ADDR_CONFIG_READ`, `SDMA1_RB_RPTR_FETCH_HI`, `SDMA1_RB_RPTR_FETCH`, `SDMA1_IB_OFFSET_FETCH`, `SDMA1_PHYSICAL_ADDR_LO`, `SDMA1_PHYSICAL_ADDR_HI`, `SDMA1_HOLE_ADDR_LO`, and `SDMA1_HOLE_ADDR_HI`.
- Runtime status: `SDMA1_STATUS_REG`, `SDMA1_STATUS1_REG`, `SDMA1_STATUS2_REG`, and `SDMA1_STATUS3_REG` expose idle, full/empty FIFO, command, memory request, semaphore, interrupt, VM command, TLBI/GCR, invalidation, queue match, and queue-id state fields.
- Firmware/debug controls: `SDMA1_PROGRAM`, `SDMA1_UCODE_CHECKSUM`, `SDMA1_F32_CNTL`, `SDMA1_F32_COUNTER`, `SDMA1_FREEZE`, `SDMA1_PHASE0_QUANTUM`, `SDMA1_PHASE1_QUANTUM`, `SDMA1_PHASE2_QUANTUM`, `SDMA1_ID`, and `SDMA1_VERSION`.
- Error detection and atomic controls: `SDMA1_EDC_CONFIG`, `SDMA1_EDC_COUNTER`, `SDMA1_EDC_COUNTER_CLEAR`, `SDMA1_ATOMIC_CNTL`, `SDMA1_ATOMIC_PREOP_LO`, and `SDMA1_ATOMIC_PREOP_HI`.
- UTCL1 translation/cache fields: `SDMA1_UTCL1_CNTL`, `SDMA1_UTCL1_WATERMK`, `SDMA1_UTCL1_RD_STATUS`, `SDMA1_UTCL1_WR_STATUS`, `SDMA1_UTCL1_INV0`, `SDMA1_UTCL1_INV1`, `SDMA1_UTCL1_INV2`, `SDMA1_UTCL1_RD_XNACK0`, `SDMA1_UTCL1_RD_XNACK1`, `SDMA1_UTCL1_WR_XNACK0`, `SDMA1_UTCL1_WR_XNACK1`, `SDMA1_UTCL1_TIMEOUT`, and `SDMA1_UTCL1_PAGE`.
- Performance monitoring: `SDMA1_PERFMON_CNTL`, result registers, tag delay range, `SDMA1_PERFCOUNTER0_*`, and `SDMA1_PERFCOUNTER1_*`.
- Logging/status placeholders: `SDMA1_GPU_IOV_VIOLATION_LOG` has only a register comment in this chunk, while `SDMA1_GPU_IOV_VIOLATION_LOG2` defines `INITIATOR_ID`; `SDMA1_INT_STATUS` exposes the full interrupt-status data word; `SDMA1_AQL_STATUS` exposes complete-signal and invalid-command empty indicators.

### SDMA1 Queue Blocks

Lines 3616-5197 define repeated queue programming surfaces for SDMA1 GFX, PAGE, and RLC queues:

- Full queue blocks are visible for `SDMA1_GFX`, `SDMA1_PAGE`, and `SDMA1_RLC0` through `SDMA1_RLC5`.
- A partial `SDMA1_RLC6` block begins at line 5139 and is visible through the `CMD_VMID` shift in `SDMA1_RLC6_IB_CNTL` at line 5197.
- Each full queue block follows the same shape: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, status, watermark, doorbell offset, CSA address, IB sub-remaining size, preempt, dummy register, write-pointer poll address, AQL control, minor pointer update, `MIDCMD_DATA0` through `MIDCMD_DATA8`, and `MIDCMD_CNTL`.
- `SDMA1_GFX` additionally has `SDMA1_GFX_CONTEXT_CNTL__RESUME_CTX`, which is not present in the repeated PAGE/RLC blocks visible here.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is preprocessor availability: including this header makes the listed constants available to whichever C translation unit includes it.

The practical driver control flow that uses these macros is outside the chunk:

- Initialization code writes control registers by packing values with the `__SHIFT` and `__MASK` constants.
- Runtime queue management updates read/write pointers, doorbells, indirect-buffer addresses, AQL fields, context save area addresses, and preemption controls.
- Interrupt, reset, hang-detection, virtualization, and debug paths read status and error registers and decode fields with these masks.

## State And Data Effects

This chunk has no direct state mutation. It defines numeric constants for manipulating hardware state located in memory-mapped registers.

The hardware state represented by these bitfields includes:

- SDMA1 global enablement and interrupt policy, including trap, UTC L1, page interrupt, context-empty interrupt, frozen interrupt, and IB preempt interrupt bits.
- Power, clock, memory, and scheduling state, including power-gating requests/status, clock soft overrides, quantum fields, burst controls, credits, and relaxed-ordering controls.
- Ring-buffer and indirect-buffer state for SDMA queues, including base addresses, pointer offsets, pointer polling, writeback, ring VMID, ring privilege, IB VMID, IB base/size, and skip counts.
- Queue execution and context state, including selected/idle/expired/exception, context-switch readiness, preempted/preempt-disable, doorbell capture, write-pointer update failures, watermarks, CSA address, preemption request, AQL enable/packet size/packet step, and mid-command save/restore data.
- Translation/cache and fault state, including UTCL1 redo, invalidation, watermarks, page fault/null, XNACK address/vector/VMID, timeout, page attributes, VMID invalidation vectors, and physical-address validity.
- Error, performance, and diagnostic state, including EDC counters, firmware checksum, F32 halt/step/reset, performance counter selection/results, AQL status, interrupt status, and IOV initiator logging.

## Dependencies

This header segment depends on the surrounding generated register-header set:

- Register address-offset macros are not defined here. They are expected to come from the paired GC 10.1.0 register offset headers or other AMDGPU ASIC register headers.
- This file is included directly by AMDGPU/AMDKFD code such as `amdgpu/gfx_v10_0.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/nv.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/gfxhub_v2_0.c`, `amdkfd/kfd_packet_manager_v9.c`, `amdkfd/kfd_mqd_manager_v10.c`, and `amdkfd/kfd_device_queue_manager_v10.c`.
- Driver code normally depends on helper macros from AMDGPU register utility headers to apply these field definitions, rather than using the shifts and masks manually everywhere.
- Equivalent or near-equivalent SDMA mask definitions also appear in ASIC-specific headers such as `sdma/sdma_4_4_0_sh_mask.h`, `sdma0/sdma0_4_2_sh_mask.h`, and `sdma1/sdma1_4_2_sh_mask.h`; consumers must include the header matching the active ASIC/IP version.

No Linux kernel symbols, types, or function declarations are introduced by this chunk itself.

## Risks And Invariants

- The chunk boundaries split register definitions. `SDMA0_RLC7_RB_CNTL` begins before line 2604, and `SDMA1_RLC6_IB_CNTL` continues after line 5197. A merged report or any generated documentation must stitch those fields across chunk boundaries.
- Mask/shift pairs are a hardware ABI. A single incorrect bit position can program the wrong hardware field, causing queue hangs, memory faults, interrupt storms, missed interrupts, power-management failures, or invalid DMA behavior.
- Many queue blocks are intentionally repetitive. Mechanical refactoring or deduplication outside the generator would be risky because small per-queue differences can matter, such as `SDMA1_GFX_CONTEXT_CNTL__RESUME_CTX`.
- Address fields encode alignment requirements in their shifts and masks: many low address fields start at bit 2, IB base low fields start at bit 5, and high address fields have either full-width or reduced-width masks. Callers must not treat all address fields as interchangeable 32-bit values.
- VMID and privilege fields in ring and IB controls are security-sensitive in a GPU virtualization and process-isolation context.
- Doorbell, write-pointer polling, and read-pointer writeback fields must remain coherent with queue memory allocation, endian/swap policy, and CPU-visible writeback buffers.
- UTCL1 invalidation, XNACK, page, and physical-address fields are tied to GPUVM behavior. Misdecoding these fields can hide real page faults or invalidate the wrong VMID/range.
- Relaxed-ordering and cache/translation fields affect memory ordering. Incorrect programming can produce subtle data corruption even if queues appear to run.
- Placeholder register comments without field macros, such as `SDMA1_GPU_IOV_VIOLATION_LOG` and several `*_DOORBELL_LOG` comments, indicate named registers whose bit layout is not exposed here. Consumers may still access the whole register through address macros elsewhere.
- Numeric literals use an `L` suffix and are intended as 32-bit register masks. On unusual build configurations, callers should still combine them through the kernel's normal unsigned register helpers to avoid sign-extension or width surprises.

## Unresolved Cross-Chunk References

- The first three `SDMA0_RLC7_RB_CNTL` shift macros and the `RPTR_WRITEBACK_ENABLE` shift are outside the requested range, immediately before line 2604.
- The masks for `SDMA1_RLC6_IB_CNTL`, plus the rest of the RLC6 queue block and later RLC queues if present, are outside this chunk after line 5197.
- Register address definitions, register-instance mappings, and generated comments describing access permissions or reset values are outside this `*_sh_mask.h` line range.
- Actual programming sequences, ordering constraints, delays, polling loops, and reset/hang recovery behavior are in AMDGPU/AMDKFD source files that include this header, not in the header itself.
- The generator or source register database that produced this file is not visible here, so field intent beyond the macro names and bit positions must be confirmed against AMD register specifications or adjacent generated headers.


### chunk_2037b9f31d20_0003 lines 5198-7638

# Chunk Research: chunk_2037b9f31d20_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 5198-7638

## Scope

This chunk is part of a generated AMD GC 10.1.0 register field header. It contains only C preprocessor constants: field `__SHIFT` values and field `_MASK` values for hardware registers. There are no functions, structs, enums, includes, or executable statements in this range.

The range contains about 2,170 `#define` exports, split almost evenly between shift and mask constants. The visible register groups are:

- Tail of the SDMA1 RLC6/RLC7 queue context area, continuing from a prior chunk.
- `gc_grbmdec` global graphics register bus manager fields.
- `gc_cpdec` command processor fields.
- Start and most of the visible `gc_padec` primitive assembler/scan-converter/front-end geometry fields, ending mid-register.

## API Surface

The public API is the macro namespace itself. Consumers include this header and combine these constants with register address macros from `gc_10_1_0_offset.h`, default values from `gc_10_1_0_default.h`, and AMDGPU bitfield helpers or manual masking/shifting.

Main exported families in this chunk:

- `SDMA1_RLC6_*` and `SDMA1_RLC7_*`: ring buffer, indirect buffer, write-pointer polling, read-pointer writeback, context status, doorbell, CSA address, AQL, preemption, watermark, dummy, and mid-command data/control fields. These describe queue context state for SDMA instance 1 RLC queues 6 and 7.
- `GRBM_*`: global graphics status, per-SE status, power control, clock gating, wait-idle, soft reset, read/write/IOV error capture, trap registers, scratch registers, GFX selection/control, IH credit, UTCL2 invalidation ranges, fence ranges, and nowhere register fields.
- `CP_*`: command processor CPC/CPF/MEC/ME/PFP/CE status, busy, stalled, free-count, halt, compare/count, instruction pointer, context, preemption, ring pointer, write-pointer polling, queue threshold, queue availability, command index/data, ROQ/STQ/MEQ/CEQ queue statistics.
- `VGT_*`, `WD_*`, `GE_*`, `IA_UTCL1_*`, `GFX_PIPE_CONTROL_*`, `CC_GC_*`, and `GC_USER_*`: vertex/geometry front-end FIFO depths, cache invalidation, ring sizes, UTCL1 control/status, work distributor control/QoS, primitive configuration, geometry engine control/status, shader-array configuration, and DMA primitive/control fields.
- `PA_*`: clipper, setup, scan converter, binner, PBB, primitive header, FIFO sizing, sideband delays, and enhancement/tile steering fields. These include many enable/disable bits and performance/workaround toggles.

The macro naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

## Control Flow

There is no direct runtime control flow in this chunk. Compile-time flow is simple textual substitution by the C preprocessor.

Runtime behavior is indirect: AMDGPU/KFD code reads or writes hardware registers and uses these macros to extract or compose field values. For example, status polling code can test `GRBM_STATUS2__EA_BUSY_MASK`, and queue setup code can write SDMA, CP, or PA fields by shifting a value by `__SHIFT` and masking with `_MASK`.

The chunk order follows hardware address blocks, not program logic:

- Lines 5198-5519 continue SDMA1 RLC queue definitions.
- Lines 5521-5997 cover `gc_grbmdec`.
- Lines 5999-6834 cover `gc_cpdec`.
- Lines 6836-7638 cover the beginning of `gc_padec`.

## State Model

The constants describe persistent and transient GPU hardware state, not software-owned storage.

- Queue state: SDMA ring/IB pointers, bases, sizes, doorbells, CSA addresses, AQL controls, preemption bits, and mid-command data.
- Global graphics state: GRBM busy/idleness bits, per-SE pipeline status, power and clock control, soft reset bits, trap/error capture, scratch registers, IOV error status, and invalidation/fence ranges.
- Command processor state: CP busy/stalled/status snapshots, MEC/ME/PFP/CE counters, instruction pointers, context/preemption controls, ring pointers, ROQ/STQ/MEQ/CEQ availability and thresholds.
- Geometry/rasterization state: VGT, WD, GE, IA, PA clip/setup/scan-converter/binner/PBB FIFO sizing and control fields.

Several fields are status-only or diagnostic by naming, while others are controls or workaround toggles. The header itself does not encode access permissions, reset ordering, polling timeouts, side effects, or whether a field is read-only/write-only.

## Dependencies

Direct textual dependencies are minimal because this header only defines macros. Practical dependencies visible from nearby files and usage:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h` supplies `mm*` register addresses and base indexes for the same GC 10.1.0 blocks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h` supplies reset/default values for many matching registers.
- Consumers include AMDGPU and KFD sources such as `gfx_v10_0.c`, `gfxhub_v2_0.c`, `sdma_v5_0.c`, `nv.c`, `mxgpu_nv.c`, `amdgpu_amdkfd_gfx_v10.c`, `kfd_mqd_manager_v10.c`, `kfd_packet_manager_v9.c`, and `kfd_device_queue_manager_v10.c`.
- Some SDMA register field names also exist in SDMA-specific generated headers, so include order and ASIC-family selection matter.

## Risks

- Because these constants map directly to hardware bit layouts, any incorrect shift or mask can produce silent register corruption, bad status decoding, broken queue setup, hangs, or missed error conditions.
- The chunk is generated-style data with no type checking. A mask from one register can be accidentally used with another register if names are manually selected incorrectly.
- Several fields are named as disables, workarounds, ECO spares, or performance/clock-gating controls. Misprogramming them may affect stability, power, or performance even when the code compiles cleanly.
- Boundary truncation is significant for chunk research: the first and last register groups are incomplete in this slice, so a merged report must not infer full field coverage from this chunk alone.
- The header does not document register side effects, required sequencing, ASIC revision exceptions, or security/virtualization constraints. Those semantics must come from driver code, generated register specs, or surrounding chunks.

## Unresolved Cross-Chunk References

- The chunk begins after the `//SDMA1_RLC6_IB_CNTL` comment and after its `__SHIFT` definitions. Lines before 5198 define `SDMA1_RLC6_IB_CNTL__IB_ENABLE__SHIFT`, `IB_SWAP_ENABLE__SHIFT`, `SWITCH_INSIDE_IB__SHIFT`, and `CMD_VMID__SHIFT`; this chunk only contains the matching masks.
- The SDMA1 RLC6 block itself started earlier, so register address block context and preceding RLC6 RB fields are in a prior chunk.
- The chunk ends before `PA_SC_TILE_STEERING_CREST_OVERRIDE__SA_SELECT_MASK` and `PA_SC_TILE_STEERING_CREST_OVERRIDE__FORCE_TILE_STEERING_OVERRIDE_USE_MASK`, which appear immediately after line 7638.
- The next address block, `gc_sqdec`, begins after the completed tile-steering override register and is outside this chunk.
- Whole-file synthesis should reconcile this chunk with earlier/later chunks to avoid splitting SDMA, PA tile steering, and address-block summaries at artificial line boundaries.


### chunk_d127641e1290_0004 lines 7639-10062

# Chunk Research: chunk_d127641e1290_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 7639-10062

## Scope

This chunk is a middle slice of the generated GFX10.1 register shift/mask header. It contains C preprocessor constants for bitfield positions and masks; it has no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the tail of `PA_SC_TILE_STEERING_CREST_OVERRIDE`, then covers complete address-block sections for `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and the beginning/middle of `gc_rbdec`. It ends mid-register in `GB_TILE_MODE24`: the `ARRAY_MODE`, `PIPE_CONFIG`, and `TILE_SPLIT` masks are visible, while the remaining `MICRO_TILE_MODE_NEW` and `SAMPLE_SPLIT` masks continue after this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- This range contains 2,176 visible `#define` lines. Most field definitions appear as a pair: one `__SHIFT` constant plus one `_MASK` constant for the same register field.
- Consumers use these names through token-pasting register helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` and `REG_GET_FIELD(value, REGISTER, FIELD)`.
- Numeric values are 32-bit bit positions and masks, usually written as hexadecimal literals with an `L` suffix for masks.

Major visible register groups:

- Tail of `PA_SC_TILE_STEERING_CREST_OVERRIDE`: only `SA_SELECT_MASK` and `FORCE_TILE_STEERING_OVERRIDE_USE_MASK` are in this range; the comment and shift/mask siblings begin before line 7639.
- `gc_sqdec`: shader queue and scalar/vector execution controls, including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_RANDOM_WAVE_PRI`, `SQ_FIFO_SIZES`, `SQ_DSM_CNTL*`, `SH_MEM_BASES`, `SP_CONFIG`, `SQ_ARB_CONFIG`, `SH_MEM_CONFIG`, shader-rate controls, interrupt controls, SQG/SQC UTCL0 controls/status, trap base/address registers, four SQ watchpoint registers, thread-trace buffer/control/status/counter registers, indexed SQ access, SQ commands, time registers, load-balancer counters, EDC counters, write-exec address registers, and SQC miscellaneous config.
- `gc_shsdec`: `SX_DEBUG_1` plus many SPI shader processor/interpolator registers, including wave and phase controls, SPI config registers, DSM/EDC controls, wave limits, wave lifetime limit/status arrays, load-balancer/per-WGP counters, GDS/export/scoreboard buffer sizing, CSQ wave activity counters, and trap-screen address/GPR minima for P0 and P1.
- `gc_tpdec`: texture data/address controls such as `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, `TD_DSM_CNTL*`, `TD_SCRATCH`, `TA_POWER_CNTL`, `TA_CNTL`, `TA_CNTL_AUX`, `TA_STATUS`, and `TA_SCRATCH`.
- `gc_gdsdec`: global data share registers, including `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE`, protection-fault reporting, VM protection-fault reporting, EDC counters, OA DED/PHY/pipe counters, DSM controls, and watchdog/CSB control.
- `gc_rbdec`: depth backend and graphics backend registers, including `DB_DEBUG*`, stutter controls, credit/watermark/fifo controls, RMI/BC GL2 cache control, exception and DFSM controls, foreground clock-gating controls, RB redundancy/backend disable, GB address/backend mapping, GPU ID, daisy-chain control, readback address config, and `GB_TILE_MODE0` through the partial `GB_TILE_MODE24`.

## Control Flow

There is no runtime control flow in this chunk. The macro values affect driver behavior only when included by C sources that build register values or decode register fields.

Typical consuming flow:

1. A GFX10.1 source includes `gc_10_1_0_offset.h` for register addresses and `gc_10_1_0_sh_mask.h` for field layout.
2. Code obtains a register address with helpers such as `SOC15_REG_OFFSET(GC, instance, mmREGISTER)`.
3. Code uses `REG_SET_FIELD`, `REG_GET_FIELD`, or related update helpers to compose or extract bitfields from a 32-bit register value using the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
4. The value is sent to MMIO accessors such as `RREG32`/`WREG32` or stored in KFD queue/MQD structures.

Wrong constants in this header do not change C control flow directly, but can silently redirect bit writes inside hardware registers, which changes scheduling, cache, trace, trap, texture, GDS, depth-buffer, or tiling behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data describing hardware register fields for the GC 10.1 ASIC contract.
- Hardware state influenced by consumers includes SQ/SQC cache and wave scheduling controls, LDS/SP behavior, shader memory bases and memory mode, trap/TMA/TBA addresses, SQ watchpoints, thread-trace buffers and status, UTCL0 invalidation and fault state, SPI wave lifetime and limits, texture block power/debug settings, GDS protection/EDC/error-injection state, DB debug/credit/fifo/cache settings, foreground clock gating, RB disable/redundancy, GB addressing, backend mapping, and tile-mode layout.
- Repeated arrays are important state surfaces: `SQ_WATCH0`-`SQ_WATCH3`, `SQ_THREAD_TRACE_BUF0`/`BUF1`, `SPI_WF_LIFETIME_LIMIT_0`-`9`, `SPI_WF_LIFETIME_STATUS_0`-`20`, `SPI_CSQ_WF_ACTIVE_COUNT_0`-`7`, and `GB_TILE_MODE0`-`24`.
- The `*_DSM_CNTL*` and EDC/OA definitions expose diagnostic and error-injection fields; consumers must distinguish debug/test paths from production configuration.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; this chunk only defines field layout, not MMIO offsets.
- Known in-tree include consumers include `amdgpu/gfx_v10_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/sdma_v5_0.c`, and KFD files such as `amdkfd/kfd_mqd_manager_v10.c`, `amdkfd/kfd_device_queue_manager_v10.c`, and `amdkfd/kfd_packet_manager_v9.c`.
- Field macros depend on common AMDGPU register helper macros that paste `REGISTER` and `FIELD` tokens into the `REGISTER__FIELD__SHIFT`/`REGISTER__FIELD_MASK` names.
- Absolute register access depends on SOC15 base/offset infrastructure and MMIO helpers, not on this header alone.
- Similar generated headers for other GC/GFX generations contain related field names but are not interchangeable; field positions differ across ASIC versions.

## Risks And Invariants

- Exact field layout is the key invariant. A one-bit shift or mask error can compile cleanly while programming the wrong hardware field.
- Shift and mask pairs must stay synchronized. For example, a field shifted at bit `0x1f` must have a matching high-bit mask such as `0x80000000L`.
- Token names are API. Renaming a register or field macro breaks token-pasting consumers even if the numeric value is unchanged.
- This chunk begins and ends mid-register-family. Chunk-local completeness checks must allow missing siblings for `PA_SC_TILE_STEERING_CREST_OVERRIDE` at the start and `GB_TILE_MODE24` at the end.
- Repeated register families must preserve numbering and identical field shapes where hardware expects them. Copy/paste drift in `SQ_WATCH*`, `SPI_WF_LIFETIME_*`, `SPI_CSQ_WF_ACTIVE_COUNT_*`, or `GB_TILE_MODE*` would be easy to miss in review.
- Debug, fault, and error-injection fields such as DSM, EDC, protection-fault, trap, and thread-trace controls can affect stability or observability if used with the wrong polarity.
- Some masks intentionally occupy reserved or unused bits. Static analysis should not remove them as dead definitions without checking generated-header consumers and ASIC documentation.

## Unresolved Cross-Chunk References

- Lines before 7639 contain the rest of `PA_SC_TILE_STEERING_CREST_OVERRIDE`, including the comment and visible shift definitions for the masks at this chunk's start.
- Lines after 10062 contain the remaining `GB_TILE_MODE24` masks, `GB_TILE_MODE25` and later tile-mode definitions, and the rest of `gc_rbdec`.
- Register offsets, base-index data, and address-block base addresses are outside this chunk in `gc_10_1_0_offset.h` and SOC15 base infrastructure.
- The generated source database or hardware specification that explains field semantics, reserved bits, and legal values is not present in this chunk.
- Runtime use sites that decide when to program SQ, SPI, TA/TD, GDS, DB, RB, and GB registers are outside this header and must be inspected separately for behavioral control flow.


### chunk_0b7bd3c6ec26_0005 lines 10063-12437

# Chunk Research: chunk_0b7bd3c6ec26_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 10063-12437

## Scope

This chunk is a middle slice of the generated AMD GC 10.1.0 shift/mask register header. It contains C preprocessor constants for register bitfield shifts and masks; it has no functions, structs, enums, executable statements, or include-guard boundary.

The requested range starts inside the `GB_TILE_MODE24` definition, with only its final masks visible, then continues through complete `GB_TILE_MODE25`-`GB_TILE_MODE31`, `GB_MACROTILE_MODE0`-`GB_MACROTILE_MODE15`, color-buffer and RMI/GCVM-related fields, and ends inside `GCVM_CONTEXT2_CNTL` after five shift definitions. The visible range has 2,183 `#define` lines: 1,093 `__SHIFT` constants and 1,090 `_MASK` constants. The mismatch is expected from the partial register definitions at both chunk boundaries.

Visible address-block comments identify generated register groups for `gc_gceadec2`, `gc_spipdec2`, `gc_gceadec3`, `gc_rmi_rmidec`, `gc_pmmdec`, `gc_utcl1dec`, `gc_gcatcl2dec`, `gc_gcvml2pfdec`, and `gc_gcvml2vcdec`. The earlier part of the chunk continues register definitions without a new address-block marker.

## APIs And Data Defined

The API surface is macro-only. Each register field is represented by a pair of constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants to construct, extract, and update MMIO register bitfields in GC 10.1.0 hardware registers.

Major visible register families:

- `GB_TILE_MODE24` fragment, complete `GB_TILE_MODE25`-`GB_TILE_MODE31`, and `GB_MACROTILE_MODE0`-`GB_MACROTILE_MODE15`: graphics backend tile-array mode, pipe configuration, tile split, micro-tile mode, sample split, bank width/height, macro-tile aspect, and bank-count fields.
- `CB_*` and `GC_USER_RB_*`: color buffer hardware controls, DCC configuration, memory read/write arbiter weights, GL2 cache policy, stutter read-latency thresholds, cache eviction points, render-backend redundancy, and backend-disable fields.
- `gc_gceadec2` and `gc_gceadec3` `GCEA_*`: address-decoder/SDP controls, virtual-channel credits, request pass/write/atomic overrides, memory arbitration, latency sampling, performance counters, EDC counters, DSM controls, GL2C/XBR credits and maxburst, probe mapping, error status, DRAM bank arbitration, address hashing, return-memory reservation, and SDP enablement.
- `gc_spipdec2` `SPI_*`: PQ event scanning/queue controls, compute pipe selection, and WIF threshold fields.
- `gc_rmi_rmidec` `RMI_*`, `CC_RMI_REDUNDANCY`, and `GC_USER_RMI_REDUNDANCY`: RMI global control/status, xbar configuration, UTCL1/XNACK controls, demux, formatter, scoreboard, arbiter, clock, CID map, spare bits, and redundancy repair fields.
- `gc_pmmdec` and `GCR_*`: PMM mode/disable status plus GCR PIO access, global control, target disable, command/status, and spare fields.
- `gc_utcl1dec`: `UTCL1_CTRL`, `UTCL1_ALOG`, invalidation-request disable, and GCRD target-disable masks for L1 translation/cache behavior.
- `gc_gcatcl2dec`: `GC_ATC_L2_*` controls, cache-data windows, parity/status fields, clock gating, memory power, and SDP port controls.
- `gc_gcvml2pfdec`: `GCVM_L2_*` controls/status, dummy-page and invalidation controls, protection-fault controls/status/addresses/defaults, identity aperture/physical offset fields, MM group route classes, reserved client IDs, parity controls, clock controls, GCR control, and walker throttle fields.
- `gc_gcvml2vcdec`: complete `GCVM_CONTEXT0_CNTL` and `GCVM_CONTEXT1_CNTL` field definitions, plus the first five `GCVM_CONTEXT2_CNTL` shifts.

## Control Flow

There is no runtime control flow in this chunk. The generated constants participate in control flow indirectly when included by C files that program registers:

1. A GC/GFX/KFD source includes `gc/gc_10_1_0_offset.h` and this `gc/gc_10_1_0_sh_mask.h`.
2. Register-access macros select an MMIO register offset from the offset header.
3. Bitfield helper macros use this chunk's `__SHIFT` and `_MASK` constants to compose or decode field values.
4. The resulting values are read from or written to hardware through amdgpu/KFD register access helpers.

Bad constants in this chunk can change runtime behavior by programming wrong field positions while still compiling cleanly.

## State And Data Effects

The chunk itself is immutable compile-time data and performs no reads or writes. Consumer code uses it to affect hardware state in graphics tiling, color-buffer behavior, cache and memory arbitration, SDP/GCEA credits, RMI routing/status, PMM/GCR controls, UTCL1 translation behavior, ATC L2 cache behavior, GCVM L2 page-walk/cache/protection-fault handling, and per-VM-context fault policy.

The constants also define how drivers interpret hardware status state. Examples include RMI busy/error fields, ATC L2 parity/status fields, GCEA error/status and EDC count fields, GCVM protection fault status fields, and cache/parity counters.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; this chunk provides field positions, not register addresses.
- Related generated defaults live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`.
- Direct include users visible in this tree include `amdgpu/gfx_v10_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, `amdkfd/kfd_mqd_manager_v10.c`, `amdkfd/kfd_device_queue_manager_v10.c`, and `amdkfd/kfd_packet_manager_v9.c`.
- The same macro naming convention is shared with neighboring generated GC headers such as `gc_10_3_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, and later GC versions; cross-version similarity should not be treated as proof that values are interchangeable.
- Register manipulation depends on driver helper macros/functions outside this chunk, typically token-pasting the register and field names into `_MASK`/`__SHIFT` constants.

## Risks And Invariants

- Numeric values are hardware ABI data. Changing a mask or shift can silently corrupt register programming even when all C code still builds.
- Each field's shift and mask must describe the same bit range. Chunk-local pair validation must account for the fact that line 10063 starts mid-register and line 12437 ends mid-register.
- Macro names are part of the API. Token-pasting consumers depend on exact register, field, and suffix spelling, including repeated instance names such as `GCVM_CONTEXT0_CNTL`, `GCVM_CONTEXT1_CNTL`, and `GCVM_CONTEXT2_CNTL`.
- Repeated register shapes are intentional. Examples include tile/macro-tile mode arrays, GCEA performance counter configs, GCEA credit windows, RMI spare/status blocks, reserved client-ID controls, and GCVM context controls.
- The `_MASK_MASK` naming pattern in fields whose logical field name already ends in `MASK` is intentional generated output, for example RMI skid FIFO error-mask fields. It should not be normalized manually.
- Some fields represent fault, parity, invalidation, VMID, and cache-policy controls. Incorrect values can cause GPU hangs, unhandled faults, stale translations, wrong cache behavior, or misleading diagnostic status.
- Reserved and spare fields are still exposed as generated masks; their semantics are not recoverable from this header alone and should not be repurposed without hardware documentation or generator input.

## Unresolved Cross-Chunk References

- Lines before 10063 contain the beginning of `GB_TILE_MODE24`; only its final two masks are visible here.
- Lines after 12437 contain the remaining `GCVM_CONTEXT2_CNTL` shifts and masks, likely followed by later GCVM context definitions in the same repeated pattern.
- The actual register offsets, base indices, and reset defaults are in sibling generated headers, not in this chunk.
- Field enum meanings are not present here. Values for fields such as cache policy, page-table depth, tile mode, arbiter mode, request type, and fault action require external hardware documentation or consuming driver code.
- The generated source database for GC 10.1.0 is not visible, so gaps, reserved ranges, and ASIC-specific field differences cannot be independently justified from this chunk alone.


### chunk_c34d57ce82f8_0006 lines 12438-14887

# Chunk Research: chunk_c34d57ce82f8_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`  
Line range: 12438-14887

## Scope

This chunk is a generated-style AMD GC 10.1.0 register shift/mask header segment. It contains only C preprocessor constants for bit positions and masks; it defines no functions, structs, enums, storage, includes, or executable logic.

The range starts inside `GCVM_CONTEXT2_CNTL`, continues through GCVM context control and invalidation registers, crosses two GCMC shared VM address blocks, then covers a large part of the GCEA DRAM/address decode block. It ends inside `GCEA_ADDRDEC1_ADDR_CFG_CS01`.

Major visible areas:

- Tail of `GCVM_CONTEXT2_CNTL` plus complete `GCVM_CONTEXT3_CNTL` through `GCVM_CONTEXT15_CNTL`.
- `GCVM_CONTEXTS_DISABLE`, which has one disable bit per context 0-15.
- `GCVM_INVALIDATE_ENG0` through `GCVM_INVALIDATE_ENG17` semaphore, request, acknowledge, and address range fields.
- `GCVM_CONTEXT0` through `GCVM_CONTEXT15` page table base, start, and end address low/high fields.
- `gc_gcvmsharedpfdec` and `gc_gcvmsharedvcdec` GCMC VM/aperture controls for MMIO, PCI, DRAM top, framebuffer, AGP, system aperture, reset, HBM address windows, and L1 TLB behavior.
- `gc_gceadec` GCEA controls for client-to-group and group-to-VC maps, request lazy/queue/CAM/priority tuning, address normalization, address hashing, harvested address windows, and channel-select address decode registers.

## APIs And Macro Surface

The public API is macro-only. Each visible register field follows the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with matching GC 10.1.0 register-offset headers and AMDGPU register helpers or generic bitfield operations. The macros are not self-validating; they only provide bit placement.

Visible macro families include:

- `GCVM_CONTEXT[2-15]_CNTL`: context enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults. Context 2 is partial at the start; contexts 3-15 are complete in this chunk.
- `GCVM_CONTEXTS_DISABLE`: individual `DISABLE_CONTEXT_0` through `DISABLE_CONTEXT_15` bits.
- `GCVM_INVALIDATE_ENG[0-17]_SEM`: one-bit invalidation engine semaphores.
- `GCVM_INVALIDATE_ENG[0-17]_REQ`: per-VMID invalidation request bitmap, flush type, L2 PTE/PDE0/PDE1/PDE2 invalidation controls, L1 PTE invalidation, protection-fault status-address clearing, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG[0-17]_ACK`: per-VMID invalidation acknowledgement bitmap plus semaphore acknowledgement.
- `GCVM_INVALIDATE_ENG[0-17]_ADDR_RANGE_LO32/HI32`: invalidate address range low/high fields.
- `GCVM_CONTEXT[0-15]_PAGE_TABLE_{BASE,START,END}_ADDR_{LO32,HI32}`: low/high address pieces for context page table base and valid virtual address range boundaries.
- `GCMC_VM_*` and `GCMC_SHARED_VIRT_RESET_*`: VM northbridge MMIO/aperture, framebuffer/AGP/system aperture, memory top, cacheable DRAM, reset, HBM lock/window, and L1 TLB control fields.
- `GCEA_DRAM_*`: read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM depth/reorder controls, page burst limits, and priority aging/queuing/fixed/urgency/quantum threshold controls.
- `GCEA_ADDRNORM*`, `GCEA_ADDRDEC*`, and `GCEA_ADDRDECDRAM*`: address range normalization, interleave/channel/die/socket selection, DRAM hole/NP2 channel config, bank/misc decode, XOR hash selection, harvest controls, base/mask/config/select/column/RM fields for chip-select address decoding.

## Control Flow

There is no direct runtime control flow in this chunk. The implied hardware programming flows are encoded by register groupings:

- VM context setup code writes context control fields, page-table base addresses, and start/end ranges before enabling address translation for a VMID/context.
- Fault policy setup uses the per-context protection fault interrupt/default bits to decide which page-fault classes interrupt and what default behavior hardware applies.
- TLB invalidation flows acquire or observe an invalidation engine semaphore, program optional address range registers, write a per-VMID request with selected L1/L2/PDE flush fields, then poll or wait for the matching ACK bits.
- Shared VM/aperture setup programs MMIO, framebuffer, AGP, system aperture, cacheable DRAM, local HBM, and L1 TLB controls as part of early GPU memory-management initialization.
- GCEA memory scheduling setup maps clients to groups and groups to virtual channels, then tunes read/write request accumulation, CAM depth, reorder limits, page burst bounds, and priority coefficients.
- GCEA address decode setup establishes normalized address ranges, DRAM hashing, harvest windows, chip-select base/mask/config values, and bank/row/column/RM bit selectors.

## State Represented

The chunk models hardware register state as compile-time constants:

- VM context state: enable/disable status, page table depth, block size, retry policy, fault interrupt/default policy, page table base address, and start/end range.
- TLB invalidation state: engine semaphore ownership, per-VMID request and acknowledgement masks, selected flush scope, clear-fault-status command bit, 4K-only mode, and low/high address range bounds.
- Aperture and memory window state: MMIO base/limit, top-of-DRAM values, framebuffer offset/location, AGP range, system aperture low/high/default addresses, cacheable DRAM range, local HBM range and lock, and virtual reset request bits for VF/PF contexts.
- L1 TLB state: enable, system access mode, unmapped system aperture access behavior, advanced driver model enable, ECO bits, and memory type.
- DRAM arbitration state: client grouping, group-to-virtual-channel routing, lazy accumulation thresholds/timeouts, CAM depths, reorder limits, page burst limits, priority aging, queuing, fixed, urgency, and quantum thresholds.
- Address normalization and decode state: range validity, legacy MMIO hole, interleave channel/die/socket counts, base/limit/offset addresses, DRAM hole control, NP2 channel config, bank group/row/column/bank counts, bank/row/column/RM selectors, chip-select enables, and address masks.
- Hash and harvest state: XOR enable bits and column/row/bank/chip-select XOR masks, bank harvest force controls, and harvest non-available address windows.

## Dependencies

This header segment depends on the broader AMDGPU generated-register ecosystem:

- Matching GC 10.1.0 offset/address definitions are required to pair these field masks with actual MMIO register addresses.
- Driver code must use the same naming convention and bitfield helpers to compose, update, and extract fields without corrupting adjacent bits.
- Correctness depends on the ASIC register specification and generator inputs that produced this file and its sibling address headers.
- Adjacent chunks are needed for full definitions of registers truncated at the line-range boundaries.

No C type, function, global variable, or local include dependency is introduced by this chunk itself.

## Risks

- The chunk starts mid-register: `GCVM_CONTEXT2_CNTL` is missing its comment and early shift definitions for `ENABLE_CONTEXT`, `PAGE_TABLE_DEPTH`, `PAGE_TABLE_BLOCK_SIZE`, and retry fields. A merged report must combine the previous chunk before treating context 2 as complete.
- The chunk ends mid-register: `GCEA_ADDRDEC1_ADDR_CFG_CS01` only shows three shift definitions here. Its remaining shifts and all masks continue in the next chunk.
- Many register blocks are mechanically repeated across contexts, invalidation engines, read/write paths, chip-select groups, and secondary chip-select groups. A generator mismatch or manual edit would compile but could target the wrong bit field at runtime.
- The macros do not encode access semantics. Names such as `REQ`, `ACK`, `SEMAPHORE`, `LOCK`, `RESET_REQ`, `CS_EN`, and `XOR_ENABLE` imply side effects or status behavior that must be confirmed in register documentation and consuming code.
- Address fields use mixed granularities and split low/high registers. Consumers must apply the correct address alignment and unit semantics; the masks alone do not state whether values are byte, page, or larger-granularity addresses.
- TLB invalidation request programming is high risk because stale ACK bits, wrong VMID masks, or overly broad flush fields can cause hangs, stale translations, or unnecessary global invalidation.
- GCEA priority, hashing, harvest, and address decode fields directly affect memory routing and performance. Incorrect values may silently misroute memory accesses or degrade arbitration behavior.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require care with integer types and read-modify-write operations, especially in code that treats mask constants as signed longs on unusual build configurations.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `GCVM_CONTEXT2_CNTL` and to compare context 2 against contexts 3-15.
- Previous chunk: likely contains earlier GCVM context controls and should clarify whether context 0 and context 1 control fields mirror the visible context pattern.
- Next chunk: needed to complete `GCEA_ADDRDEC1_ADDR_CFG_CS01` and the remaining `GCEA_ADDRDEC1` decode register families.
- Next chunk: needed to see whether `GCEA_ADDRDEC1` mirrors the complete `GCEA_ADDRDEC0` base/mask/config/select/column/RM pattern visible in this chunk.
- External consumers: needed to determine which fields are written during initialization, which are polled, which are read-only status, which are write-one-to-clear/command bits, and whether reserved or unused bits must be preserved.


### chunk_9af7ffd0557b_0007 lines 14888-17391

# Chunk Research: chunk_9af7ffd0557b_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 14888-17391

## Scope

This chunk is part of a generated AMD GPU GC 10.1.0 register field header. It contains C preprocessor constants only: `*_SHIFT` bit positions and `*_MASK` bit masks for fields inside graphics, memory/address-decode, texture/cache, shader-program, and compute-dispatch registers. There are no functions, types, inline helpers, branches, loops, or runtime data structures in this line range.

The chunk starts in the middle of `GCEA_ADDRDEC1_ADDR_CFG_CS01`; earlier lines in the same register define the register comment and the first field shifts. It ends after `COMPUTE_USER_DATA_2`, while `COMPUTE_USER_DATA_3` and later user-data registers continue in the next chunk.

## APIs And Constants

The exported API surface is a large macro set consumed by AMDGPU and AMDKFD driver code that includes `gc/gc_10_1_0_sh_mask.h`. The macro naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit index for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in a 32-bit register value, usually with an `L` suffix.
- Full-width payload/data fields use `0xFFFFFFFFL`; small one-bit enables use single-bit masks; packed nibbles and small counters use contiguous subfield masks.

Major macro families visible in this chunk:

- `GCEA_ADDRDEC1_*`: address decoder field definitions for chip-select pairs and secondary chip-selects. These cover row, column, bank, bank-group, rank/memory routing, channel-bit, high-column enable, row-MSB inversion, and address-selection fields.
- `GCEA_IO_*`: IO read/write client-to-group maps, combine flush controls, group burst controls, priority age/queue/fixed/urgency controls, urgency masking, and priority quantization fields.
- `GCEA_SDP_*`: SDP arbitration, priority, credit, tag reserve, and VCC/VCD reserve fields.
- `TCP_*` and `TCI_*`: texture/cache block invalidation, status, control, credit, buffer-address hashing, EDC count, and TCI control/status fields.
- `SPI_SHADER_*`: shader processor register fields for PS, VS, GS, ES, HS, and LS stages, including program addresses, checksums, resource registers, user-data registers, request controls, preference-priority counters, and accumulator fields.
- `COMPUTE_*`: compute dispatch state, dimensions, thread counts, program address/resource registers, VMID, limits, static CU/thread management, restart coordinates, tracing, request controls, priority accumulators, relaunch payloads, restore addresses, and initial user-data registers.

## Control Flow

There is no executable control flow in this chunk. Its behavior is compile-time substitution by the C preprocessor. Runtime control flow exists in consumers that combine these masks and shifts with register read/write helpers, packet builders, queue setup, shader setup, or debug paths.

The logical ordering is hardware-register order rather than software execution order. Related register groups are laid out contiguously so that consumers can include the header and address individual bitfields by symbolic name.

## State Model

This chunk defines the shape of hardware state, not software-owned state. Each macro describes how a specific field is packed into a hardware register:

- GCEA address-decode state describes memory address mapping: bank groups, rows, columns, chip-select groups, rank/memory bits, channel bit placement, and row-MSB inversion controls.
- GCEA IO and SDP state describes arbitration and priority state for memory/IO request grouping, urgency, queueing, credits, reserves, and burst/flush behavior.
- TCP/TCI state describes texture/cache invalidation, busy status, control flags, cache crediting, buffer hashing, and error/count fields.
- SPI shader state describes per-stage shader program setup: code addresses, program resources, checksums, user-data SGPR payloads, scheduler/request behavior, and priority accounting.
- Compute state describes dispatch geometry, program resources, scratch/packet addresses, VMID, CU enable masks, temporary ring sizing, relaunch/restore controls, and per-dispatch user data.

The header does not enforce valid field values. Callers must shift, mask, and validate values according to hardware rules before programming registers.

## Dependencies

Direct dependencies in this chunk are limited to the C preprocessor and inclusion by other AMD driver files. Observed include users in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nv.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c`

The corresponding address/header definitions are expected in sibling GC 10.1.0 register headers, especially files that provide register offsets. These mask macros are normally paired with register-address macros and AMDGPU helper macros/functions that construct field values.

Similar macro names exist in other GC generation headers such as `gc_9_0_sh_mask.h`, `gc_10_3_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, and `gc_12_0_0_sh_mask.h`, so version-specific includes matter.

## Risks

- Because this is generated hardware interface data, a single wrong mask or shift silently programs the wrong hardware bits. The most sensitive groups in this chunk are address-decode, shader resource, compute dispatch, CU enable, and scratch/restore/relaunch fields.
- The chunk contains many repeated register families with stage or index suffixes. Copy/paste or generator mistakes can be hard to spot because neighboring definitions are intentionally similar.
- Consumers can misuse full-width fields such as shader user data, dispatch IDs, restart coordinates, and relaunch payloads if they assume narrower semantic limits than the hardware actually uses, or fail to reserve high control bits such as relaunch `IS_EVENT` and `IS_STATE`.
- Field masks in this header do not encode access permissions, reset values, side effects, or valid enumerations. Those constraints must come from hardware documentation or higher-level driver code.
- Cross-generation macro reuse is risky: identical names across GC versions may not imply identical semantics for every ASIC.

## Unresolved Cross-Chunk References

- Lines before 14888 contain the start of `GCEA_ADDRDEC1_ADDR_CFG_CS01`, including its comment and first field shifts. This chunk only sees the latter part of that register definition.
- Earlier chunks likely define GCEA address-mask/base-address registers that provide the broader context for the address decoder macros in this chunk.
- Later lines continue the `COMPUTE_USER_DATA_n` sequence after `COMPUTE_USER_DATA_2`; the full compute user-data register set is not visible here.
- Later chunks may define additional compute, wave, trap, or shader-control registers that complete the compute/shader programming model introduced here.
- This chunk references only mask/shift symbols. The register offset definitions and the runtime helpers that apply these macros are outside this file slice.


### chunk_a1bc7668e1a5_0008 lines 17392-19845

# Chunk Research: chunk_a1bc7668e1a5_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 17392-19845

## Scope

This chunk is a middle slice of the generated GC 10.1.0 shift/mask header. It contains data-only C preprocessor definitions for hardware register bitfields: each register comment is followed by `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The requested range starts in the `COMPUTE_USER_DATA_*` sequence at `COMPUTE_USER_DATA_3`, continues through most of the `gc_cppdec` command-processor address block, then starts the `gc_spipdec` SPI block. It ends inside the `SPI_RESOURCE_RESERVE_CU_6` register definition after the `WAVES__SHIFT` macro; the remaining `SPI_RESOURCE_RESERVE_CU_6` field/mask macros are outside this chunk.

The range contains 2,164 `#define` lines, 286 register/comment delimiters, four blank lines, and no functions, structs, enums, typedefs, or executable statements.

## APIs And Data Defined

- The public API surface is the generated macro namespace used by AMD GPU register access helpers. For each visible field, the `__SHIFT` macro gives the low bit position and the `_MASK` macro gives the unshifted bit mask in the 32-bit register word.
- The visible `COMPUTE_USER_DATA_3` through `COMPUTE_USER_DATA_15`, `COMPUTE_DISPATCH_END`, and `COMPUTE_NOWHERE` registers expose full-width `DATA` fields. `COMPUTE_DISPATCH_TUNNEL` exposes `OFF_DELAY` and `IMMEDIATE`.
- The `gc_cppdec` block covers command processor and queue-management fields: CP/CPC/CPG/CPF UTCL1 control/status/error fields, ring-buffer base/control/read/write pointers, doorbell ranges and controls, interrupt enable/status registers, ME/MEC pipe priority and VMID fields, context/preemption/suspend controls, DDID fields, graphics HQD/MQD fields, DMA watchpoint fields, jump-table status fields, RCIU CAM data, soft reset, and shader-debug enable controls.
- Ring-buffer and HQD control registers repeat a common field shape around `RB_BUFSZ`, `RB_BLKSZ`, `BUF_SWAP`, `MIN_AVAILSZ`, `MIN_IB_AVAILSZ`, `CACHE_POLICY`, `RB_VOLATILE`, `RB_NO_UPDATE`, `RB_EXE`, and pointer-write enables. GFX HQD forms add queue-specific fields such as `KMD_QUEUE`, `CE_HQD_NEQ_RB_HQD`, `DEQUEUE_REQ`, `MAPPED`, `QUEUE_IDLE`, and MQD control fields.
- Interrupt macros appear in generic and per-ring families: `CP_INT_CNTL`, `CP_INT_STATUS`, `CP_INT_CNTL_RING0..2`, `CP_INT_STATUS_RING0..2`, CPC interrupt control/status, and ME1/ME2 pipe interrupt control/status/debug blocks.
- DMA watchpoint macros define four watch slots with address, mask, VMID, read/write, any-VMID, and status-report fields.
- The `gc_spipdec` portion defines SPI arbitration, wave-control, graphics-debug trap configuration/mask/data, compute queue reset, and the beginning of per-CU resource reserve fields for VGPR, SGPR, LDS, waves, and barriers.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly when included by driver code that composes or extracts register fields.

Typical consuming flow is:

1. A GC 10.1.0 consumer includes `gc_10_1_0_offset.h` for register offsets and `gc_10_1_0_sh_mask.h` for field masks/shifts.
2. Code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct mask operations, or packet/register-table builders with a register name and field name.
3. Preprocessor token pasting resolves the requested field to `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. The resulting value is written to or read from MMIO, doorbell, packet, MQD, or queue-management paths.

Bad values in this chunk do not create C branches by themselves, but they can change driver behavior by enabling the wrong interrupt bit, extracting the wrong status bit, programming an invalid ring/HQD control value, or targeting the wrong queue/debug/watchpoint field.

## State And Data Effects

- The chunk itself has no mutable state, allocation, I/O, or side effects.
- Its constants are compile-time data for hardware state manipulation. Consuming code can use them to mutate CP ring state, HQD/MQD queue state, doorbell routing, VMID/preemption/suspend state, UTCL1 translation behavior, interrupt masks/status clears, DMA watchpoints, and SPI debug/resource controls.
- Many masks occupy high bits, including full-width masks such as `0xFFFFFFFFL` and sign-bit masks such as `0x80000000L`. Consumers must use unsigned-width-safe operations when composing values.
- Repeated blocks encode instance state. Examples include ring 0/1/2 interrupt fields, ME1/ME2 pipe fields, DMA watch slots 0-3, and SPI resource reserve CU slots. The instance number is part of the macro API.
- The `SHIFT` and `MASK` definitions are paired data. A field should be treated as valid only when both the shift and matching mask are available from this header as a whole; this chunk ends before the `SPI_RESOURCE_RESERVE_CU_6` pair set is complete.

## Dependencies

- Direct users in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`, `gfxhub_v2_0.c`, `sdma_v5_0.c`, `amdgpu_amdkfd_gfx_v10.c`, `nv.c`, `mxgpu_nv.c`, and KFD v10 queue/MQD files such as `kfd_mqd_manager_v10.c`, `kfd_packet_manager_v9.c`, and `kfd_device_queue_manager_v10.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; it supplies `mm...`/`reg...` addresses while this file supplies field packing constants.
- Field composition depends on AMD register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, and related MMIO/packet helpers in the AMDGPU/KFD code.
- The macro names and numeric values are generated from the ASIC register database. Neighbor GC/GFX generation headers contain similar field names for other IP versions, but this file is the GC 10.1.0 contract.
- Hardware semantics are external to this header. The file names fields such as `CP_GFX_HQD_DEQUEUE_REQUEST__DEQUEUE_REQ`, `CP_SD_CNTL__SPI_EN`, or `SPI_GDBG_TRAP_CONFIG__TRAP_EN`, but it does not document programming sequences or legal values.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit shift or mask error can silently program the wrong hardware field while still compiling.
- Macro spelling is an API. Token-pasting helpers depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names, including instance numbers and prefixes such as `CP`, `CPC`, `CPG`, `CPF`, and `SPI`.
- Repeated register families must stay internally aligned. Per-ring interrupt blocks and per-pipe ME/MEC blocks look very similar but have intentional differences, such as ring0 including resume/suspend fields where ring1/ring2 do not in this chunk.
- Some visible names look inconsistent because they mirror hardware naming, for example `ENABLE_OVERIDE_QUEUEID`/`OVERIDE_QUEUEID` in `CP_GFX_HPD_STATUS0`; spelling normalization would break consumers.
- Reserved fields are explicitly represented in several registers. Consumers or validation scripts must not drop `RSVD` macros if generated code expects them.
- Chunk-local completeness checks need boundary awareness. The range begins after `COMPUTE_USER_DATA_0..2` and ends before the rest of `SPI_RESOURCE_RESERVE_CU_6`, so register-family coverage is intentionally partial.
- `L`-suffixed masks near or above bit 31 should be handled carefully by tooling that parses constants outside the C compiler, especially on hosts where `long` width or signed interpretation differs.

## Unresolved Cross-Chunk References

- Earlier chunks contain the include guard, header license, preceding address blocks, and the start of the compute-user-data sequence through `COMPUTE_USER_DATA_2`.
- Later chunks contain the remainder of `SPI_RESOURCE_RESERVE_CU_6`, subsequent SPI registers, later address blocks, and the closing include guard.
- Address offsets for these fields are not in this chunk; they must be resolved through `gc_10_1_0_offset.h`.
- The driver routines that actually program CP rings, HQDs, interrupts, doorbells, UTCL1 controls, DMA watchpoints, and SPI debug registers are outside this source range.
- The authoritative generator or register database that explains field legality, reset values, and programming order is not visible here.


### chunk_27ac85362094_0009 lines 19846-22343

# Chunk Research: chunk_27ac85362094_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 19846-22343

## Scope

This chunk is a generated AMD GC 10.1.0 register shift/mask header slice. It contains C preprocessor constants only: `*_SHIFT` macros define bit positions and `*_MASK` macros define raw bit masks for hardware register fields. There are no functions, structs, enums, variables, includes, or executable statements in this range.

The requested range starts in the middle of `SPI_RESOURCE_RESERVE_CU_6`, continues through several shader processor interface, command processor queue, DIDT/CAC/throttle, TCP, GDS, depth-buffer/render-backend, scissor, and color-buffer mask register groups, and ends inside `PA_SC_VPORT_SCISSOR_13_TL`.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU register access code. The visible macros follow the generated forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk contains 2,158 `#define` lines: 1,078 shift definitions and 1,080 mask definitions. The mismatch is caused by arbitrary chunk boundaries: the opening `SPI_RESOURCE_RESERVE_CU_6` shifts before `BARRIERS` are outside the range, while the trailing `PA_SC_VPORT_SCISSOR_13_TL` masks are outside the range.

Major visible groups:

- SPI resource reservation and shader controls: `SPI_RESOURCE_RESERVE_CU_6` through `_CU_15`, matching `SPI_RESOURCE_RESERVE_EN_CU_0` through `_CU_15`, plus `SPI_COMPUTE_WF_CTX_SAVE`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, and `SPI_SHADER_RSRC_LIMIT_CTRL`.
- `gc_cpphqddec`: command processor/queue macros for HPD ROQ offsets and status, UTCL1 error reporting, MQD base/control, HQD active/VMID/persistent state, pipe/queue priority, quantum, packet queue base/read/write pointers, doorbell/control fields, IB/IQ timers, dequeue/offload/semaphore/message controls, HQ scheduler/status/control, EOP ring controls, context-save state, GDS resource state, HQD errors, AQL control, suspend/DDID/dequeue status fields.
- `gc_didtdec`: indirect DIDT index/data and auto-increment enable fields.
- `gc_gccacdec`: GC CAC aggregation/control, DIDT controls/weights, throttle controls/status, EDC controls/threshold/status/overflow/rolling delta, and CAC/SE indirect index/data/perf counter fields.
- `gc_tcpdec`: TCP watchpoint address/control registers, TCP control, UTCL0 controls/status, and performance-counter filter/filter-enable fields.
- `gc_gdspdec`: GDS VMID base/size pairs for VMIDs 0-15, GDS GWS and OA per-VMID assignments, GWS/OA reset masks, compute max wave ID, GDS enhance/restore fields, and compute/graphics/VS/PS/GS context-switch status/count fields.
- `gc_gfxdec0`: DB render/count/depth/stencil/HTILE/base-address/cache-control fields; screen/window/generic/viewport scissor fields; cliprect and edge rule fields; coherency destination base fields; texture address base fields; color target and shader output masks.

## Control Flow

There is no local control flow. These are compile-time constants only.

Expected consuming flow outside this chunk is:

1. Select a register address from the matching GC 10.1.0 address header.
2. Use these `SHIFT` and `MASK` constants with AMDGPU register helper macros or generated tables to pack field values, preserve unrelated bits during read/modify/write, or decode readback values.
3. Program shader resource reservation, command-processor queue state, GDS allocation/reset state, TCP watch/perf filters, or graphics pipeline DB/CB/scissor state depending on the selected register.

This header does not define register addresses, legal enum values, reset values, read/write permissions, ordering constraints, polling loops, or write-one-to-clear behavior.

## State And Data Effects

This chunk has no storage and changes no software or hardware state by itself. Its constants describe stateful hardware fields that consumers may use to configure or inspect GPU blocks:

- SPI fields can reserve VGPR/SGPR/LDS/wave/barrier resources per CU and enable reservations by type, queue mask, or reserve-space-only mode. Shader controls expose compute wavefront context-save behavior, arbitration, feature toggles, and resource limits.
- CP/HQD fields describe queue activation, VMID binding, persistent queue state, packet queue and indirect buffer pointers, doorbell write-pointer polling, dequeue/offload/AQL behavior, EOP handling, context-save resources, DDID pointers, and error/status reporting.
- DIDT/CAC/throttle/EDC fields describe power, current, throttling, and error-detection related control/status surfaces.
- TCP fields describe memory watchpoints, UTCL0 behavior/status, and performance counter filtering.
- GDS fields describe VMID-owned GDS/GWS/OA resources, reset masks, wave ID bounds, context-switch counters, and restore/enhancement controls.
- DB/CB/PA fields describe depth/stencil/HTILE base addresses and formats, render override behavior, cache controls, target/shader output masks, clip/scissor rectangles, edge rules, and coherency destination bases.

Incorrect masks or shifts would not be caught by the compiler but can corrupt adjacent hardware fields during register updates. Likely symptoms include queue setup failures, stuck or misreported HQD state, incorrect VMID resource ownership, broken throttling/EDC diagnostics, invalid TCP watch/perf filtering, depth/stencil corruption, incorrect scissor clipping, disabled or misrouted color outputs, or GPU hangs from malformed CP queue state.

## Dependencies

- The direct language dependency is the C preprocessor; inclusion exposes global macros to C code.
- These field macros depend on matching GC 10.1.0 register address definitions, typically in the companion generated `gc_10_1_0_d.h`-style header. This slice does not provide MMIO offsets.
- Consumers depend on AMDGPU register helper conventions that pair `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with address macros for field extraction and update.
- Semantic correctness depends on AMD GC 10.1.0 hardware metadata. Field names provide hints, but reset defaults, valid values, side effects, access modes, and required programming sequences are not encoded here.
- Repeated per-instance families are part of the generated contract: CU reservation macros must stay aligned across CU indices, GDS VMID/GWS/OA macros must stay aligned across VMIDs 0-15, and viewport scissor macros must stay aligned across viewport indices.
- Address-block comments (`gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, `gc_tcpdec`, `gc_gdspdec`, `gc_gfxdec0`) provide grouping only; they are comments, not machine-checked namespaces.

## Risks And Invariants

- The chunk is not self-contained. It begins after the `SPI_RESOURCE_RESERVE_CU_6` comment and after four of that register's shift definitions, and it ends before the remaining `PA_SC_VPORT_SCISSOR_13_TL` shift/mask definitions plus the corresponding bottom-right scissor register.
- Bitfield integrity is the core invariant. Each mask must match its field shift and width; many registers pack several fields into one 32-bit value, so a wrong mask can silently alter neighboring controls.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should retain their literal width and suffix. Generated helper code may rely on these exact constants for arithmetic and type promotion behavior.
- Reserved fields and reserved-register macros are still API. Consumers generally need to preserve reserved bits unless hardware documentation says a write is required.
- Some generated field names encode hardware-specific spelling and casing. Renaming for style would break downstream users even if the name appears awkward.
- Several control groups contain enable/value pairs or base/base-high pairs. Programming only one side of such a pair can produce partially applied state, such as an override value with no enable bit or a 64-bit base address with stale high bits.
- CP/HQD and MQD fields are high risk because queue programming usually has strict sequencing requirements outside this header. The masks alone do not communicate when a queue must be inactive, drained, or synchronized before a write.
- DB/CB/PA fields can affect render correctness without immediate driver failures. Bad shifts can manifest as clipped rendering, incorrect depth/stencil layout, wrong target channel masks, or cache coherency issues.

## Unresolved Cross-Chunk References

- Lines before 19846 contain the start of `SPI_RESOURCE_RESERVE_CU_6`, including its comment and `VGPR`, `SGPR`, `LDS`, and `WAVES` shift definitions.
- Earlier SPI reservation definitions for lower CU indices are outside this range, so this chunk cannot verify complete per-CU symmetry from CU 0 onward.
- Lines after 22343 contain the rest of `PA_SC_VPORT_SCISSOR_13_TL`, `PA_SC_VPORT_SCISSOR_13_BR`, and likely later viewport scissor instances. This chunk cannot verify the full viewport series.
- The include guard, file license, generation metadata, and any top-of-file comments are outside this range.
- Matching register address macros are outside this slice, so offsets, address spaces, indexed-register behavior, and broadcast/instance semantics are unresolved.
- Runtime AMDGPU call sites are outside this chunk; they are needed to determine which fields are actively used, which are read-only status, and which require specific synchronization or hardware sequencing.
- Hardware reference metadata is outside this chunk; valid field values, reset defaults, access permissions, side effects, and silicon-specific restrictions remain unresolved.


### chunk_ec42b3e31784_0010 lines 22344-24800

# Chunk Research: chunk_ec42b3e31784_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 22344-24800

## Scope

This chunk is a generated-style AMD GC 10.1 register bitfield header slice. It contains C preprocessor `#define` constants for register field shifts and masks, plus `//REGISTER_NAME` separator comments. There are no functions, structs, enums, storage definitions, or executable statements in this line range.

The visible API follows the standard AMDGPU register-header convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field start bit.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.

The chunk contains 2164 `#define` entries. It starts in the middle of `PA_SC_VPORT_SCISSOR_13_TL` and ends in the middle of `VGT_GS_ONCHIP_CNTL`, so both boundaries are incomplete.

## API Surface

Major register groups visible in this chunk:

- PA/SC viewport and raster setup: tail of viewport scissor 13, viewport scissor 14-15, `PA_SC_VPORT_ZMIN_0` through `PA_SC_VPORT_ZMAX_15`, raster configuration, screen extent, tile steering override, grid distribution, line stipple, stereo, and point/line size controls.
- CP context identity/perf bits: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, and `CP_VMID`.
- VGT draw and topology controls: max/min vertex index, index offset, multi-primitive reset index, DMA base/init/event registers, immediate data, output path, tessellation/HOS controls, group primitive/vector controls, geometry shader mode, and the start of on-chip GS control.
- CB/SX color and blending controls: GL2 cache policy, blend constants, DCC control, coverage output, pixel shader downconvert, blend optimization epsilon/control, per-MRT blend optimization, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, copy-state markers, and `CB_COLOR_CONTROL`.
- DB depth/stencil controls: stencil operations and references, depth control, EQAA, and shader depth/stencil export behavior.
- PA/CL clipping and viewport transform controls: `PA_CL_VPORT_*` scale/offset registers for viewports 0-15, six user clip plane vectors, programmable near clip Z, clip control, VTE control, VS output control, NaN/Inf behavior, object/primitive ID control, and NGG control.
- SPI shader interpolation/export controls: `SPI_PS_INPUT_CNTL_0` through `_31`, VS output export configuration, PS input enable/address masks, interpolation control, PS input control, barycentric control, temporary ring size, and shader index/position/Z/color export formats.
- Primitive filtering/rasterization policy: primitive filter controls, small primitive filter controls, over-rasterization control, and culling/raster mode flags.

Common field layouts include:

- Full 32-bit float or integer payload registers with `DATA_REGISTER`, `VPORT_*`, `BLEND_*`, `MAX_INDX`, or tessellation min/max masks of `0xFFFFFFFFL`.
- Repeated 16-bit lower/upper fields such as stencil reference/masks, point width/height, point min/max size, and line pattern/repeat fields.
- Packed 4-bit nibbles for shader color formats, downconvert selectors, blend optimization epsilon, and vector conversion/offset fields.
- Per-MRT repeated control layouts for MRT0-MRT7 blend state and SX optimization state.
- High-bit enable/status/policy fields using masks such as `0x40000000L`, `0x80000000L`, `0xF0000000L`, and `0xFFFF0000L`.

## Control Flow

There is no runtime control flow in this chunk. The only behavior is compile-time macro substitution by consumers:

1. AMDGPU GC 10.1 code includes this generated mask header together with matching register offset headers.
2. Register helper macros or inline routines combine caller values with the `__SHIFT` and `_MASK` constants.
3. The resulting packed values are written to, or decoded from, GPU hardware registers.

Hardware sequencing is implied by register names, not implemented here. Consumers must handle state ordering for viewport setup, shader export/interpolation programming, render target blending, depth/stencil state, VGT draw setup, NGG/GS mode, cache/DCC policy, and copy-state transitions outside this header.

## State Model

This header owns no C state. It describes symbolic views of hardware-backed graphics pipeline state:

- PA/SC/CL state covers viewport bounds and Z ranges, viewport transforms, clip planes, clip/cull flags, rasterizer mode, primitive filtering, stereo mapping, line stipple, and point/line sizes.
- SPI state covers pixel shader input interpolation mapping, barycentric input enables and addresses, temporary ring sizing, and shader export format declarations.
- SX/CB state covers render-target downconversion, blend optimization, blend equations/factors, blend constants, color control, coverage output, DCC and GL2 cache policy.
- DB state covers depth/stencil compare/write behavior, front/back stencil reference/masks, EQAA sample policy, and shader depth/stencil/mask export rules.
- VGT state covers vertex index bounds, index offsets, DMA draw initiation, primitive grouping, tessellation/HOS mode, output path selection, and geometry shader operating mode.
- CP state exposes the current pipe/ring/VMID and context perfmon enable field.

The mutable state lives in GPU registers; these macros are constants used to preserve bitfield layout when software reads, modifies, or writes those registers.

## Dependencies

Direct dependencies are limited to the C preprocessor and the downstream code that expects these exact generated symbol names. This header supplies bit positions and masks but not register addresses; consumers must pair it with matching GC 10.1 address headers, likely in the same `asic_reg/gc` include family.

Typical downstream users are AMDGPU command submission, graphics pipeline state emission, shader setup, render backend/color/depth state programming, and register access helpers that form packed register values from shift/mask pairs. The authoritative source for numeric correctness is the AMD register database or generator that produced this header.

## Risks

- Boundary incompleteness: line 22344 begins with `PA_SC_VPORT_SCISSOR_13_TL__WINDOW_OFFSET_DISABLE__SHIFT` without the earlier `TL_X` and `TL_Y` shift definitions from the same register; line 24800 stops after only `VGT_GS_ONCHIP_CNTL__ES_VERTS_PER_SUBGRP_MASK`.
- Generated repetition risk: large repeated blocks for 16 viewports, 32 PS input controls, 8 MRT blend controls, and paired group vector controls are vulnerable to generator or copy/paste drift where one instance silently differs.
- Width and signedness risk: masks use `L` suffixes, including high-bit and all-bit masks such as `0x80000000L`, `0xF0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`; consumers should use unsigned 32-bit register types to avoid signed conversion surprises.
- Reserved-field risk: `VGT_GS_MODE` exposes `RESERVED_*` masks in this chunk. Callers should avoid setting reserved bits unless existing hardware programming tables explicitly require them.
- Hardware ordering risk: fields for draw initiation, cache policy, DCC control, shader export format, DB shader control, and GS/NGG mode can have ordering requirements relative to command processor packets and pipeline flushes that are not represented in this header.
- Cross-register consistency risk: viewport, clip, shader input, blend, and depth/stencil state are split across many registers. Correct behavior depends on consumers programming consistent sets, not individual masks in isolation.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `PA_SC_VPORT_SCISSOR_13_TL`, including its register separator and earlier field definitions.
- Next chunk must provide the remaining `VGT_GS_ONCHIP_CNTL` fields and masks after `ES_VERTS_PER_SUBGRP_MASK`.
- Whole-file analysis should correlate these shift/mask macros with the matching GC 10.1 register offset header and any generated enum/value headers.
- Runtime programming order and legal field values must be resolved in AMDGPU GC/GFX state emission sources that consume these macros, not in this macro-only chunk.


### chunk_cc468cf376a9_0011 lines 24801-27320

# Chunk Research: chunk_cc468cf376a9_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 24801-27320

## Scope

This chunk is a middle slice of the generated GC 10.1.0 shift/mask header for AMD GPU register bitfields. It contains preprocessor constants only: each visible register block is introduced by a `//REGISTER_NAME` comment and then defines `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.

The range starts in the tail of `VGT_GS_ONCHIP_CNTL` by providing the `GS_PRIMS_PER_SUBGRP` and `GS_INST_PRIMS_IN_SUBGRP` masks whose shifts are mostly above this chunk. It then covers large graphics-pipeline blocks for primitive assembly, streamout, rasterization, antialiasing, color buffer render targets, and command processor counters/semaphores. It ends at the complete `CP_WAIT_SEM_ADDR_HI` block; the next block, `CP_DMA_PFP_CONTROL`, begins immediately after this range.

The chunk has 2,145 visible `#define` lines and 373 register/comment markers. There are no functions, structs, enums, typedefs, inline helpers, or executable statements.

## APIs And Data Defined

- Public API surface is the macro namespace consumed by AMD register helpers: `REGISTER__FIELD__SHIFT` gives the low bit for a field, while `REGISTER__FIELD_MASK` gives its already-positioned 32-bit mask.
- Primitive/raster pipeline definitions include `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, `PA_SC_LINE_CNTL`, `PA_SC_AA_CONFIG`, `PA_SU_VTX_CNTL`, guard-band clip/discard adjustment registers, conservative rasterization control, binning control, and NGG mode control.
- VGT/IA/WD definitions cover geometry and draw setup: `VGT_GS_PER_ES`, `VGT_ES_PER_GS`, `VGT_GS_OUT_PRIM_TYPE`, `VGT_DMA_SIZE`, `VGT_DMA_INDEX_TYPE`, primitive ID enable/reset, draw payload controls, `IA_MULTI_VGT_PARAM`, GS/ES ring item sizes, tessellation distribution, shader stage enables, LS/HS config, tessellation factor parameters, GS instance count, and streamout configuration.
- DB and alpha/depth-related definitions include `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, `DB_PRELOAD_CONTROL`, `DB_ALPHA_TO_MASK`, and polygon offset controls.
- Antialiasing sample-location definitions dominate the raster section. `PA_SC_AA_SAMPLE_LOCS_PIXEL_X0Y0_*`, `X1Y0_*`, `X0Y1_*`, and `X1Y1_*` pack sample coordinate nibbles for samples 0-15 across four pixel positions. `PA_SC_AA_MASK_X0Y0_X1Y0` and `PA_SC_AA_MASK_X0Y1_X1Y1` pack per-sample coverage masks.
- Color buffer definitions cover `CB_COLOR0` through `CB_COLOR7`. For each target, the chunk defines base, pitch, slice, view, info, attrib, DCC control, CMASK/FMASK base and slice, clear words, and DCC base field macros. Later repeated blocks define 8-bit base extension registers for color, CMASK, FMASK, and DCC bases, plus `ATTRIB2` and `ATTRIB3` metadata for all eight targets.
- Command processor and statistics definitions begin at `// addressBlock: gc_gfxudec`. This section defines EOP done address/data/fence fields, streamout addresses, 64-bit primitive and invocation counters, doorbell offsets, pipe/streamout cache-policy controls, scratch registers, append/atomic preop data, ME memory read/write addresses/data, and semaphore wait/signal address fields.
- Many full-register data fields intentionally use `0xFFFFFFFFL` masks with shift `0x0`, such as counts, scratch registers, clear words, append data, and low/high halves of 64-bit values.

## Control Flow

There is no runtime control flow in this chunk. It influences runtime behavior indirectly when C code includes this header and uses token-pasting/register-field macros to construct values for MMIO writes or decode MMIO reads.

The typical consuming flow is:

1. A GFX10/Navi source file includes `gc_10_1_0_offset.h` for register addresses and this header for field positions.
2. Code calls macros such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`.
3. Those helpers paste `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this file into mask/shift expressions.
4. The composed value is written to a register using the offset macro, or an existing register value is decoded into a field value.

Because this chunk covers draw, raster, color-buffer, streamout, CP stats, and semaphore/doorbell fields, bad constants here can redirect hardware state transitions without any C control-flow changes. For example, a wrong color-buffer DCC mask can alter compression programming, and a wrong CP semaphore address mask can corrupt wait/signal packet state.

## State And Data Effects

- The chunk itself is immutable compile-time data and has no side effects.
- Consuming state includes graphics pipeline mode bits, primitive assembly parameters, GS/tessellation/NGG setup, streamout buffer sizing and offsets, depth/HTILE policy, AA sample positions, conservative rasterization controls, color render-target layout/compression metadata, and command processor event/counter/semaphore state.
- Repeated `CB_COLORn_*` definitions represent eight render target slots. Consumers generally program these as arrays or per-slot sequences; all slots must preserve the same field layout with only the target index changing.
- Address-like fields encode alignment in the mask: doorbells use `DOORBELL_OFFSET` shifted by 2 with mask `0x0FFFFFFC`, append/ME memory addresses use low bits masked off, and semaphore addresses split swap bits from address bits.
- Several fields with names ending in `_HI` or `_LO` are halves of 64-bit counters or addresses. Correct pairing with neighboring offset definitions is required for coherent 64-bit values.
- The CP section marks some fields/registers obsolete, such as `CP_SC_PSINVOC_COUNT1_*` and `SCRATCH_UMSK`/`SCRATCH_ADDR`; those names remain part of the generated macro API and may be retained for ABI/source compatibility with common register tables.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; it supplies `mm...` register address macros for the field macros in this chunk.
- This header is included by `amdgpu/gfx_v10_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, and KFD queue/MQD management files including `amdkfd/kfd_mqd_manager_v10.c`, `amdkfd/kfd_device_queue_manager_v10.c`, and `amdkfd/kfd_packet_manager_v9.c`.
- Field composition depends on AMD helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`; those helpers assume the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming convention used here.
- Many visible register names correspond to state images in clear-state headers such as `amdgpu/clearstate_gfx10.h`, even when those headers store raw values rather than using this field header directly.
- ASIC-family neighbors such as `gc_10_3_0_sh_mask.h`, `gc_9_1_sh_mask.h`, and older `gca/gfx_*_sh_mask.h` contain related but not identical definitions. Cross-generation similarity is useful for orientation but is not a substitute for GC 10.1.0's generated contract.

## Risks And Invariants

- The primary invariant is exact hardware bitfield fidelity. Any change to a shift or mask can compile cleanly while programming a different field or losing high bits.
- Shift/mask pairs must stay consistent. For a contiguous field of width `n`, the mask should match `((1 << n) - 1) << shift`; single-bit masks should equal `1 << shift`. Review tools should verify this mechanically but account for full-width `0xFFFFFFFFL` masks.
- Macro names are API, not comments. Token-pasting consumers break if `REGISTER`, `FIELD`, `MASK`, or `__SHIFT` spelling changes.
- The chunk starts mid-register: `VGT_GS_ONCHIP_CNTL__ES_VERTS_PER_SUBGRP__SHIFT` and related shifts are above the requested line range. A chunk-local completeness check must not flag the first two mask lines as orphaned without consulting the previous chunk.
- The chunk ends cleanly after `CP_WAIT_SEM_ADDR_HI`, but the command processor block continues with `CP_DMA_PFP_CONTROL` after line 27320. Any per-file analysis of CP DMA or semaphore behavior needs the next chunk.
- Repeated color-target definitions are copy-pattern sensitive. A single target-specific typo in `CB_COLORn_INFO`, `ATTRIB`, `DCC_CONTROL`, base extension, or metadata fields would likely compile but only break one render target slot.
- Some generation differences are subtle. For example, neighboring GC versions rename or add high-bit fields in color-buffer info and raster mode registers. Porting constants between headers by visual similarity is risky.
- Address and doorbell masks encode alignment assumptions. Widening or narrowing them can produce invalid MMIO, semaphore, append, or fence addresses even if the raw register write succeeds.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the complete `VGT_GS_ONCHIP_CNTL` block and the preceding `VGT_GS_MODE` definitions visible just before line 24801.
- Next chunk context is needed for `CP_DMA_PFP_CONTROL` and the rest of the CP DMA/PFP command-processor field definitions following line 27320.
- Absolute register addresses and address-block base indexes are outside this chunk in `gc_10_1_0_offset.h` and generated SoC base-address data.
- Runtime semantics for values placed in fields such as `EVENT_TYPE`, `OUTPRIM_TYPE`, `FORMAT`, `NUMBER_TYPE`, `TILE_MODE_INDEX`, `CACHE_POLICY`, `SEM_SELECT`, and `COMMAND` depend on external enum/value tables or packet/register documentation not present in this header slice.
- The generator or source register database that produced this header is not visible here, so the authoritative reason for obsolete fields, reserved gaps, and repeated target layouts remains external.


### chunk_e83f9db18c8e_0012 lines 27321-29925

# Chunk Research: chunk_e83f9db18c8e_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`  
Line range: 27321-29925

## Scope

This chunk is a generated AMD GC 10.1.0 register shift/mask header slice. It contains only preprocessor `#define` constants plus register/address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in the requested range.

The slice starts mid-register at the final mask definitions for `CP_WAIT_SEM_ADDR_HI`, then covers command-processor DMA/coherency, indirect-buffer, command-buffer, draw/dispatch, index, GDS, streamout, geometry, PA/SQ/SQC/TA/DB/GDS, SPI remap, MES, GUS, GL1, CH, and the beginning of GL2 cache/register-field definitions. It ends inside `GL2C_LB_DATA0`, after `GL2C_LB_DATA0__DATA__SHIFT` but before that register's mask.

## APIs And Exports

The exported API surface is a set of global C preprocessor macros naming bit positions and bit masks for GC 10.1.0 MMIO register fields. The generated naming convention is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk contributes 2,136 `#define` lines. The macros have no type safety or linkage; they are expanded by consumers that pack, unpack, or describe register fields for AMDGPU register access helpers and command processor setup code. They depend on corresponding register-address macros from the paired GC 10.1.0 address header; this file alone names fields but does not provide MMIO offsets.

## Register Groups

The first section continues command-processor definitions:

- `CP_DMA_PFP_CONTROL` and `CP_DMA_ME_CONTROL` define DMA source/destination selection, cache policy, volatile flags, and memory-log clear fields for PFP and ME paths.
- `CP_COHER_*` and `CP_ME_COHER_*` define coherency base/size/status and action-enable masks for TC/TCL1/CB/DB/SH cache maintenance.
- `CP_DMA_ME_*` and `CP_DMA_PFP_*` define source/destination address low/high words, command byte counts, address-increment controls, RAW wait, and write-combine disable bits.
- `CP_PFP_IB_CONTROL`, `CP_RB_OFFSET`, `CP_IB*_*`, `CP_CE_IB*_*`, command-buffer size/base registers, `CP_APPEND_*`, `CP_DB_*`, and `CP_CE_DB_*` describe ring, indirect-buffer, constant-engine, stream, and doorbell command buffer state.
- `CP_EOP_DONE_*`, `CP_*_COMPLETION_STATUS`, `CP_PRED_NOT_VISIBLE`, metadata base, indirect draw/dispatch addresses, index base/type, sample status, and GDS backup fields support packet completion, metadata, command submission, indexed draw, dispatch, and predicate/status plumbing.

The graphics pipeline and shader-visible state section includes:

- `RLC_GPM_PERF_COUNT_*` and `GRBM_GFX_INDEX` fields for graphics power/performance counts and SE/SA/instance targeting.
- `VGT_*`, `GE_*`, `WD_*`, and `IA_MULTI_VGT_PARAM_PIPED` fields for primitive type, index type, streamout filled sizes, vertex/index bounds and offsets, tessellation/offchip parameters, draw DMA first index, work distributor buffer bases, geometry control/user VGPRs, stereo control, PC allocation, and user VGPR enable.
- `PA_SC_*` and `PA_SU_LINE_STIPPLE_VALUE` fields for line stipple, screen extents, trap-screen coordinates, occurrence counts, and enable bits.
- `SQ_THREAD_TRACE_USERDATA_0` through `_7`, `SQC_CACHES`, `SQC_WRITEBACK`, and `TA_CS_BC_BASE_ADDR*` fields for shader trace user data, scalar cache controls/writeback, and texture address base state.
- `DB_OCCLUSION_COUNT*`, `DB_ZPASS_COUNT*`, and extensive `GDS_*` read/write/burst/atomic/GWS/OA fields for depth-count queries, global data share reads/writes, atomic operations, global wave sync resources, and ordered append state.
- `SPI_CONFIG_CNTL*_REMAP` and `SPI_WAVE_LIMIT_CNTL_REMAP` remap SPI configuration and wave-limit controls.

The `gc_cprs64dec` address block covers MES microcontroller state:

- Program counter, interrupt routine, trap vector, control, pipe priority counts, individual pipe priorities, header dump, machine interrupt enable/interrupt state, scratch index/data, instruction pointer, machine scratch/status/EPC/cause/bad-address/IP/cycle/time/instret/ISA/vendor/arch/implementation/hart fields.
- Data-cache base/op controls, machine time compare, process quantum per pipe, doorbell controls, general-purpose register pairs `CP_MES_GP0` through `CP_MES_GP9`, debug-module index/data/control/info, halt notification, trigger select/data registers, debug CSR/PC/scratch, and perfcount control.

The `gc_gusdec` address block defines GUS arbitration, priority, credit, performance, error, and L1 counter fields:

- IO and DRAM combine flush/read-write enable timers; per-group priority aging rate, age coefficient, queuing coefficient, fixed priority, urgency coefficient/mode, and quantum thresholds.
- Group burst, SDP arbitration final/QoS/credits/tag/VCC/VCD reserve/request controls, miscellaneous controls, latency sampling, performance counter result/configuration, error status, misc2, backdoor credit counters, SDP enable, channel/SA L1 command/data in/out counters, and write-response FIFO control.

The final blocks start lower-level cache/channel controls:

- `gc_gl1dec`: `GL1_ARB_CTRL`, `GL1_DRAM_BURST_MASK`, `GL1_ARB_STATUS`, `GL1_DRAM_BURST_CTRL`, `GL1_PIPE_STEER`, `GL1C_CTRL`, and `GL1C_STATUS`.
- `gc_chdec`: `CH_ARB_CTRL`, `CH_DRAM_BURST_MASK`, `CH_ARB_STATUS`, `CH_DRAM_BURST_CTRL`, `CH_PIPE_STEER`, `CH_VC5_ENABLE`, `CHC_CTRL`, `CHC_STATUS`, `CHCG_CTRL`, and `CHCG_STATUS`.
- `gc_gl2dec`: `GL2C_CTRL`, `GL2C_CTRL2`, status, address match, writeback/invalidate done, soft reset, compression/metadata control, MDC prefetch flag timer, `GL2C_CTRL3`, load-balance counter control, and the first shift for `GL2C_LB_DATA0`.

## Control Flow

There is no local control flow. Runtime behavior is produced by downstream driver code that uses these constants in register reads, writes, polling loops, and packed command/register-field tables:

1. A caller selects a GC 10.1.0 register address from the paired address header.
2. The caller uses the `__SHIFT` and `_MASK` macro pair to insert or extract a field value.
3. Hardware observes the MMIO write or updates a status register, and driver code may poll completion/status bits or acknowledge interrupts/events with subsequent writes.

The main implied flows are CP DMA programming, command buffer and indirect buffer setup, coherency/cache flush and invalidate sequencing, draw/dispatch/index configuration, GDS read/write/atomic operations, DB query counter reads, MES trap/interrupt/debug state management, GUS QoS/arbitration tuning, and GL1/CH/GL2 cache/channel control and status polling.

## State

This chunk stores no runtime state in software. It describes hardware-backed state in GC MMIO registers.

Important state modeled by the macros includes:

- Address and size state for DMA, coherency windows, metadata, indirect draw/dispatch buffers, index buffers, command buffers, doorbells, GDS backup, TA base address, and WD buffers.
- Command and control state such as DMA byte counts and address controls, CP coherency action enables, PFP load/register enable bits, IB enable, EOP done controls, draw/dispatch/index type state, GE/VGT/tessellation controls, SPI remap, and cache reset/clock/arb controls.
- Status and counter state such as CP coherency status, DMA read tags, completion statuses, sample status, RLC performance counts, streamout filled sizes, DB occlusion/ZPASS counters, GDS atomic completion/readback, GUS performance/error/credit/L1 counters, GL1/CH busy/stall state, and GL2 status/writeback-invalidate done bits.
- MES architectural/debug state including machine status, interrupt pending/enable, exception cause/address, counters/timers, debug CSR/PC/scratch, triggers, and general-purpose register windows.

## Dependencies

Direct dependencies are the matching GC 10.1.0 register address header and the AMDGPU register access macros/helpers that combine addresses with shift/mask constants. This chunk does not include definitions for register offsets, register semantics such as write-one-to-clear, or legal field values.

The macros are also implicitly tied to GC 10.1.0 hardware layout and generated-header provenance. Consumers must use them only with matching ASIC blocks. Similar names exist in other GC-generation headers, so include ordering and per-ASIC selection matter.

## Risks

- **Generated-header integrity:** A single incorrect shift or mask can silently write the wrong hardware bits, causing command submission, coherency, cache, GDS, MES, or arbitration failures.
- **Boundary incompleteness:** The chunk begins after the first `CP_WAIT_SEM_ADDR_HI` shifts and masks and ends before `GL2C_LB_DATA0__DATA_MASK`; complete register documentation requires adjacent chunks.
- **High-bit literal handling:** Many masks use high bits or full 32-bit coverage with `L` suffixes, including `0x80000000L`, `0xE0000000L`, and `0xFFFFFFFFL`. Consumers should keep operations in unsigned 32-bit register types.
- **Repeated layout drift:** Several groups repeat similar fields across PFP/ME, IO/DRAM, read/write, channel/SA, and low/high register pairs. Manual edits or partial regeneration could leave one instance inconsistent while names still compile.
- **Semantic opacity:** Names expose bit placement but not access rules. The same macro form is used for enable, reset, sticky status, counter, interrupt, debug, timer, and address fields, so callers need the register specification or existing driver flow to know read/write/ack/poll behavior.
- **Cross-generation collision:** These unscoped macros can collide with or be confused for same-named fields in other ASIC headers if multiple generations are included in the same translation unit.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of `CP_WAIT_SEM_ADDR_HI`, including `SEM_ADDR_HI`, `SEM_USE_MAILBOX`, and the shift definitions whose final masks appear at lines 27321-27323.
- The following chunk is needed for `GL2C_LB_DATA0__DATA_MASK`, `GL2C_LB_DATA1` and later GL2 load-balance/performance counter definitions.
- The paired GC 10.1.0 register address header is required to map every field macro in this chunk to MMIO offsets.
- Legal enumerated values, reset defaults, access permissions, write-one-to-clear behavior, and hardware sequencing constraints are not visible in this generated shift/mask slice.
- Full runtime behavior for CP DMA/coherency, draw/dispatch setup, GDS atomics, MES firmware/debug state, GUS QoS, and GL1/CH/GL2 cache controls is implemented in other AMDGPU driver files outside this chunk.


### chunk_4de4ad361533_0013 lines 29926-32535

# Chunk Research: chunk_4de4ad361533_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`  
Line range: 29926-32535

## Scope And Role

This chunk is a generated AMDGPU GC 10.1.0 shader/header register field mask section. It defines C preprocessor constants for register bit shifts and masks; it contains no functions, structs, enums, inline helpers, or executable control flow.

The visible API is a macro namespace for GL2 load-balance and address steering controls, many GC performance counter data and selector registers, command processor latency/draw-window controls, shader/graphics block counter selectors, color/depth filter selectors, and the beginning of RLC streaming performance monitor ring/accumulator control.

The range starts at the tail of `GL2C_LB_DATA0` with only its `DATA_MASK` visible, continues through `gc_perfddec`, `gc_gcatcl2pfcntrdec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, `gc_gcatcl2perfddec`, and most of `gc_perfsdec`, and ends at `RLC_SPM_ACCUM_SAMPLES_REQUESTED__RESERVED_MASK`.

## APIs And Visible Entry Points

The exported names follow the generated convention:

- `REGISTER__FIELD__SHIFT`: field bit position inside a 32-bit register value.
- `REGISTER__FIELD_MASK`: mask for isolating or clearing that field.
- Register comment markers such as `//SQ_PERFCOUNTER0_SELECT` group the macros that immediately follow.
- Address block markers such as `// addressBlock: gc_perfddec` divide the generated register namespace by hardware decode block.

Major visible register families:

- GL2 load-balance and steering: `GL2C_LB_DATA1` through `GL2C_LB_DATA3`, `GL2C_LB_CTR_SEL0/1`, `GL2A_ADDR_MATCH_*`, `GL2A_PRIORITY_CTRL`, `GL2A_CTRL`, and `GL2_PIPE_STEER_0/1`.
- Performance counter readback data under `gc_perfddec`: low/high counter data for CPG, CPC, CPF, GRBM, per-SE GRBM, GE, PA_SU, PA_SC, SPI, SQ, SX, GCEA, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CHCG, CB, DB, RLC, RMI, UTCL1, GCR, PA_PH, GL1A, CHA, and GUS. Most expose full-width `PERFCOUNTER_LO`, `PERFCOUNTER_HI`, or `DATA` fields.
- L2/VM performance counter data blocks: `GC_ATC_L2_PERFCOUNTER_*`, `GCMC_VM_L2_PERFCOUNTER_*`, `GCVML2_PERFCOUNTER2_*`, and `GC_ATC_L2_PERFCOUNTER2_*`.
- Performance selector/control registers under `gc_perfsdec`: CP/CPF/CPG/CPC selector and latency-stat controls, `CP_PERFMON_CNTL`, draw object/window registers, GRBM global and per-SE selectors, GE/PA/SPI/SQ/SX/GCEA/GDS/TA/TD/TCP/GL*/CH*/CB/DB selector registers, and RLC SPM controls.
- RLC streaming performance monitor and accumulator setup: `RLC_SPM_PERFMON_CNTL`, ring base/size/read/write pointers, segment sizing, mux-select address/data windows, skew/sample delay controls, accumulator data/control RAM access, accumulator status/control/mode, threshold, and requested sample count.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative hardware metadata.

The local structural flow is sequential:

1. Finish GL2C load-balance data and selector masks, then define GL2A address match, priority, control, and pipe steering fields.
2. Enter `gc_perfddec` and list readback registers for many graphics pipeline performance counters. These are mostly low/high 32-bit halves for 64-bit counter values or full-width data registers.
3. Define small dedicated L2/VM performance counter readback blocks for GC ATC L2, GCMC VM L2, and GCVML2.
4. Enter `gc_perfsdec` and define selector/control registers that choose which events feed the readback counters, including CP latency statistics and draw-window gating.
5. Define repeated selector layouts for graphics blocks. Many counters use pairs of event selectors (`PERF_SEL`, `PERF_SEL1`, or numbered variants), counter modes, performance modes, SPM modes, instance selectors, or pipe/filter selectors.
6. End in RLC SPM setup and accumulator control macros, which provide the register fields used by runtime code to configure streaming perfmon capture rings and accumulation sequences.

Downstream code is expected to pair these macros with companion register offset headers and AMDGPU register access helpers. Typical use is read/modify/write: clear a field with `_MASK`, shift a new value by `__SHIFT`, and write the composed register value.

## State And Data

All state represented here is hardware register state. The macros describe bit layout only; they do not hold state themselves.

Important state categories:

- GL2 load-balance state: four data words, two selector registers containing selector/divider fields, GL2A address match disable/mask/size, GL2A priority disable, a small GL2A arbitration/burst control, and pipe-to-channel steering maps for queues Q0 through Q3.
- Counter readback state: large groups of low/high counter halves for CP, GRBM, geometry, primitive assembly, shader processor, shader queue, shader export, cache, color/depth, RLC, RMI, translation cache, and related graphics blocks. A visible consumer must combine matching `_LO` and `_HI` fields for 64-bit counter values where hardware treats them as pairs.
- CP/perfmon control state: `CP_PERFMON_CNTL` carries normal perfmon state, SPM perfmon state, enable mode, and sample-enable fields. CP/CPF/CPG/CPC selectors choose event IDs and modes, while latency-stat selector registers carry index, clear, and enable bits.
- Draw-window state: `CP_DRAW_OBJECT`, `CP_DRAW_OBJECT_COUNTER`, `CP_DRAW_WINDOW_MASK_HI`, `CP_DRAW_WINDOW_HI`, `CP_DRAW_WINDOW_LO`, and `CP_DRAW_WINDOW_CNTL` encode object filtering and draw-window min/max/high/mode gating.
- GRBM busy/clean mask state: global `GRBM_PERFCOUNTER0/1_SELECT` fields include user-defined busy/clean mask bits for DB, CB, TA, SX, SPI, SC, PA, GRBM, CP, GDS, BCI, RLC, TCP, GE, UTCL2, EA, and RMI. Per-SE selectors expose a related but not identical set, including UTCL1 and GL1CC, with additional high selector registers for UTCL1, GL2CC, SDMA, CH, PH, PMM, GUS, and GL1CC.
- Per-block selector state: GE, PA_SU, PA_SC, SPI, SQ, SX, GCEA, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CHCG, CB, and DB selector registers define event IDs and collection modes. Some blocks use only one `PERF_SEL`, while others pack two or four event selectors across `SELECT` and `SELECT1` registers.
- Shader queue state: SQ exposes 16 performance counter selector registers, `SQC_BANK_MASK`, SPM mode, perf mode, shader-stage enable bits in `SQ_PERFCOUNTER_CTRL`, counter rate, disable-flush, and `SQ_PERFCOUNTER_CTRL2__FORCE_EN`.
- Filtering/binning state: `SPI_PERFCOUNTER_BINS` defines four min/max nibbles; `CB_PERFCOUNTER_FILTER` defines enable and selection fields for operation, format, clear, MRT, sample count, and fragment count filters.
- RLC SPM state: ring mode, sample interval, ring base low/high, ring size, segment sizing, ring read/write pointers, global/SE mux-select address/data windows, deserializer/sample/mux skew, indirect sample delay indexes/data, accumulator RAM windows, accumulator status flags, strobe controls, automatic mode bits, accumulation threshold, and requested sample count.

## Dependencies

This chunk depends on the generated AMDGPU ASIC register include ecosystem:

- Companion GC 10.1.0 offset/address headers provide register addresses. This file provides only field positions and masks.
- Earlier and later sections of `gc_10_1_0_sh_mask.h` provide adjacent macros in the same namespace. This range starts and ends inside larger generated register families.
- Runtime AMDGPU code is expected to use these constants through register access helpers and perf counter programming paths; this chunk does not show those callers.
- The generated naming convention is part of the API. The exact spelling of prefixes such as `GL2C`, `GRBM_SE0`, `GCVML2`, `RLC_SPM`, field capitalization such as `data`, `addr`, `NumbSamplesCompleted`, and suffixes such as `PERF_MODE1` must be preserved for existing call sites.
- Hardware manuals or generated metadata are needed to map event selector numeric values to semantic events. This header exposes the bit locations for selectors but not the event catalog.

## Risks And Edge Cases

- The chunk starts at line 29926 with only `GL2C_LB_DATA0__DATA_MASK`; the matching comment and `DATA__SHIFT` are immediately before the requested range. A merged per-file report must avoid treating `GL2C_LB_DATA0` as mask-only.
- The chunk ends at `RLC_SPM_ACCUM_SAMPLES_REQUESTED`; later RLC SPM fields such as accumulator write count, SE/global segment-size variants, and virtualization controls begin after line 32535.
- Many selector blocks are highly repetitive but not identical. For example, CP/CPF/CPC/CPG selectors use 10-bit event selectors plus SPM/counter modes, SQ selectors use 9-bit `PERF_SEL` plus `SQC_BANK_MASK`, CB selectors use 9-bit masks, and DB selectors use 10-bit masks. Blindly sharing constants across blocks can compile while selecting the wrong event bits.
- Several selector registers pack multiple events into one 32-bit value. Updating one `PERF_SEL` field without preserving the other selector or mode fields can unintentionally reprogram another counter.
- `SELECT1` register naming is inconsistent by design: some blocks use `CNTR_MODE2/3`, some use `PERF_MODE2/3`, and some counters have no `SELECT1` at all. Caller code must use the exact register-specific macro set.
- GRBM global and per-SE busy-mask selectors have different bit positions and different component coverage. Copying global `GRBM_PERFCOUNTER*` masks into `GRBM_SE*` registers, or the reverse, would misconfigure user-defined busy masks.
- Fields named `RESERVED` are explicitly masked in the generated output. Read/modify/write paths should preserve reserved bits where hardware requires it and should avoid synthesizing arbitrary values for those fields.
- RLC SPM control includes strobe-style fields such as `StrobeStartAccumulation`, `StrobeResetAccum`, and `StrobeStartSpm`; these are likely edge/action controls rather than persistent configuration bits. Incorrect repeated writes could reset, start, or interrupt capture unexpectedly.
- RLC SPM ring programming spans base low/high, size, read/write pointer, segment size, sample interval, mux selectors, and accumulator mode/status. Partial updates can leave a capture ring inconsistent even though every individual mask is valid.
- Some full-width data fields use `0xFFFFFFFFL`; code that shifts values before masking must avoid undefined or implementation-sensitive behavior from signed `long` promotion on unusual C environments, although Linux build targets normally handle these generated constants as intended.

## Unresolved Cross-Chunk References

- Lines before 29926 are required for the complete `GL2C_LB_DATA0` definition and for `GL2C_LB_CTR_CTRL`, which controls the load-balance counter data registers seen at this chunk boundary.
- Earlier GL2C control registers, including `GL2C_CTRL3`, precede this range and provide context for the GL2C/GL2A controls continued here.
- Later lines after 32535 continue the RLC SPM register family with accumulator write count, revised SE/global segment sizing, virtualization control/status, and additional perfmon state.
- Register address macros and any MMIO programming sequences are not present in this shift/mask header. They must be resolved from companion generated GC 10.1.0 headers and AMDGPU perfmon/RLC driver code.
- Event selector values for `PERF_SEL*`, `PERF_MODE*`, `CNTR_MODE*`, `SPM_MODE`, and filter selector fields are not defined in this chunk; external event tables or hardware documentation are needed to interpret the numeric values.


### chunk_716193857929_0014 lines 32536-35051

# Chunk Research: chunk_716193857929_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`  
Line range: 32536-35051

## Scope

This chunk is a generated AMD GC 10.1.0 register shift/mask header slice. It contains C preprocessor constants and generated register/address-block comments only. There are no functions, structs, enums, executable statements, branches, loops, locking operations, or direct MMIO accesses in this line range.

The visible API is the generated field layout namespace used by AMDGPU GC register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This slice defines 2,147 `#define` constants: 1,076 shift macros and 1,071 mask macros. The count is intentionally unbalanced because the chunk ends after the shift definitions for `RLC_RLCS_POWER_BRAKE_CNTL`; that register's masks continue in the next chunk. The chunk starts cleanly at `RLC_SPM_ACCUM_DATARAM_WRCOUNT` after the prior chunk's `RLC_SPM_ACCUM_SAMPLES_REQUESTED` definitions.

## APIs And Macro Families

The chunk covers several related GC register blocks and performance/debug/control families:

- RLC SPM/perfmon continuation: `RLC_SPM_ACCUM_DATARAM_WRCOUNT`, SPM segment sizing, virtualization pause/status, RLC perfmon state/sample enable, simple RLC performance counter selects, GPU IOV performance counter control/read/write address/data registers, and RLC perfmon clock control.
- RMI/GCR/UTCL1/PA_PH/GL1A/CHA/GUS performance counters: repeated `PERFCOUNTER*_SELECT`, `SELECT1`, and mode/control fields. These expose event select fields, counter mode fields, performance mode fields, transaction/event/TC enable selectors, VMID/CID filters, burst thresholds, soft reset, and SPM selection.
- `gc_gcatcl2pfcntldec`, `gc_gcvml2pldec`, `gc_gcvml2perfsdec`, and `gc_gcatcl2perfsdec` address blocks: ATC L2 and GCMC VM L2 performance counter config/result controls, GCVML2 performance counter select/mode fields, and GC ATC L2 perf select/mode fields.
- `gc_rlcdec` RLC main block: RLC control/status/safe-mode, memory sleep, RLCV/SMU safe-mode and commands, timestamps, GPM timers/interrupt state, load-balancing counters/configuration, microcode control, clock counters, power-gating controls, WGP status/masks, SMU/GRBM save control, SERDES access, GPM scratch/general registers, SPM interrupt/MC controls, SRM commands/indexed control access, CSIB descriptors, PACE and SMU command/argument registers, UTCL1 controls/error registers, semaphores, CP EOF/spare interrupts, prewalker UTCL1 request descriptors, R2I controls, CP scheduler and stat invalidation controls, shader profiling (`RLC_SPP_*`), SPM sample/thread-trace/clock-count registers, and CPAXI doorbell monitor state.
- `gc_rlcrdec` RLC read/control block: SPP CAM address/data/ext access and PACE scratch address/data fields.
- `gc_rlcsdec` RLC scheduler/security/control block beginning: decoder start/dump, exception registers, general registers, CGCG/SMU GFXCLK and deep-sleep controls, GPM power/status fields, IOV command/context/scheduling/VM-busy state, GRBM soft reset, power-gating/lazy-busy/WGP status readbacks, interrupt-handler semaphores/control/status, CP and SPM interrupt info/control, DSM trigger, GE fast-clock status, bootload status, and the start of `RLC_RLCS_POWER_BRAKE_CNTL`.

The constants are not typed APIs, but the macro names are a compile-time ABI for token-pasting helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and AMD SOC15 register tables. Exact spelling, separators, and suffixes are part of the contract.

## Control Flow And Programming Model

There is no direct control flow in this header slice. Runtime behavior is implied by how AMDGPU/KFD code combines these constants with matching register offsets and MMIO helpers:

1. A consumer includes `gc_10_1_0_offset.h` for register addresses and `gc_10_1_0_sh_mask.h` for bit layouts.
2. It builds register values by clearing a field mask and OR-ing a value shifted by the corresponding `__SHIFT`, or extracts fields by masking and shifting readback values.
3. The hardware observes those writes or supplies readback state through RLC, SPM, perfmon, VM L2, ATC L2, power-gating, interrupt, and profiling registers.

Several hardware sequences are visible by field names:

- RLC safe-mode entry/exit uses `RLC_SAFE_MODE__CMD`, `MESSAGE`, and `RESPONSE` fields. Local consumers in `gfx_v10_0.c` write `RLC_SAFE_MODE__CMD_MASK`, set `MESSAGE`, then poll `REG_GET_FIELD(..., RLC_SAFE_MODE, CMD)`.
- Perfmon programming selects events and modes in RMI/GCR/UTCL1/PA_PH/GL1A/CHA/GUS/ATC/GCVML2/GCMC VM L2 registers, then controls global counter enable, soft reset, result selection, and SPM routing through control/result registers.
- SPM accumulation and virtualization state is represented by data RAM write-count, segment sizes, pause request/status, sample counts, SPM interrupt state, SPM MC controls, SPM UTCL1 controls/errors, and SPM clock/sample registers.
- RLC GPM/PACE/SRM command flows use command, status, abort, timer, interrupt disable/force/status, general, argument, and scratch/indexed-control registers. The actual command sequencing and wait conditions live outside this header.
- Power-management flows use RLC memory sleep, clock gating, clock counting, dynamic/static power-gating status/request, WGP masks, load-balancing counters, deep-sleep controls, SMU clock/GRBM save handshakes, power brake control, and bootload/fast-clock status fields.
- Interrupt-related fields are present for SPM, CP, GPM, spare/PACE/RLCV, IH semaphore/status, and EOF handling. Their acknowledgement and masking semantics must be supplied by driver code and hardware docs.

## State Represented

The macros themselves are immutable compile-time constants. They describe hardware state carried by 32-bit GC MMIO registers:

- Performance counter state: event selections, counter modes, event windows, transaction/event/TC enables, VMID/CID filters, burst thresholds, resets, result control, and SPM routing.
- RLC firmware/control state: general RLC enable/status, microcode version/control, safe-mode/RLCV/SMU command handshakes, reference/GPU/GFX/REF/SPM clock counters, captured timestamps, bootload completion, and scratch/general registers.
- SPM/profiling state: SPM accumulator write count, segment sizes, pause status, interrupt info/status/control, MC control, sample count, thread-trace control, shader profiling enables/start/stop/lock/force bits, SSF thresholds, in-flight/profiling readbacks, PVT levels, stall update, PBB info, and SPP reset/CAM access.
- Power and scheduling state: dynamic/static power-gating request/status, WGP active/read masks, load-balancing counter state, max/always-on WGP masks, auto power-gating control, deep-sleep controls, SMU GFXCLK state, GPM/RLCS status, and power brake hysteresis fields.
- Virtualization/IOV state: GPU IOV perf counter address/data/control, RLC IOV command status, context location/size, scheduling block, and VM busy status.
- Fault/error/monitor state: UTCL1 and SPM/GPM UTCL1 errors, exception registers, CP stat invalidation state, doorbell monitor status/data, DIDT force stall, aborted power-down sequence, GRBM soft reset, and DSM trigger.
- Interrupt and synchronization state: GPM timers and interrupt state, SPM/CP interrupt info/control, PACE/spare/RLCV interrupt bits, semaphores, IH context/ring/VM/source/VF/credit/busy fields, and CP EOF counters.

## Dependencies And Consumers

This chunk depends on the C preprocessor and the generated AMD register-header convention. It is not useful alone; it must be paired with the GC 10.1.0 register offset header:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

The companion default-value header also exists and supplies reset/default values outside this chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`

Direct include consumers visible in this tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nv.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c`

The actual semantics depend on AMDGPU/KFD helper macros and SOC15 accessors such as `WREG32_SOC15`, `RREG32_SOC15`, `REG_SET_FIELD`, and `REG_GET_FIELD`. This header only gives bit positions and masks; it does not define legal values, reset values, access permissions, timing requirements, write-one-to-clear behavior, or required ordering.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A one-bit shift or mask error can still compile but program or decode the wrong hardware bit.
- Macro spelling is API surface. Token-pasting consumers require exact register names, field names, double underscores, and `_MASK`/`__SHIFT` suffixes.
- This range ends mid-register. `RLC_RLCS_POWER_BRAKE_CNTL` shift macros are visible here, but its masks are after line 35051. A per-chunk reader must not treat the visible `POWER_BRAKE`, `INT_CLEAR`, `MAX_HYSTERESIS`, `HYSTERESIS_CNT`, and `RESERVED` shifts as complete field definitions without the next chunk.
- Repeated performance-counter families must remain internally consistent. Many blocks share `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, `COUNTER_MODE`, and `PERF_MODE*` patterns, but widths differ by block. Copying assumptions across RMI, GCR, UTCL1, PA_PH, GL1A, CHA, GUS, ATC L2, and GCVML2 can misprogram fields.
- Fields named `RESET`, `SOFT_RESET`, `ABORT`, `INT_CLEAR`, `ACK`, `FORCE`, `DISABLE`, `ENABLE`, `STATUS`, `BUSY`, `PENDING`, `CHANGED`, `ERROR`, and `MASK` are side-effect-sensitive in typical hardware register contracts. This chunk cannot say whether a field is read-only, write-one-to-clear, self-clearing, sticky, or latched.
- Safe-mode and command/status registers imply polling loops and firmware handshakes. Incorrect use can hang or race RLC firmware, especially around `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, SRM commands, and SMU command/argument registers.
- Power-gating, clock-gating, deep-sleep, WGP mask, and SMU clock fields can affect active GPU execution. Consumers must preserve unrelated bits in read-modify-write paths and follow hardware sequencing outside this header.
- Performance-counter select masks expose field widths, not valid event IDs. Driver or tooling must use the proper event catalog for GC 10.1.0.
- Several generic `DATA`, `ADDRESS`, `SIZE`, `INDEX`, and `GENERAL_*` registers are opaque from this chunk. Their meaning depends on firmware protocol or surrounding driver code.

## Unresolved Cross-Chunk References

- Lines before 32536 contain the earlier RLC SPM accumulator controls, including `RLC_SPM_ACCUM_CTRL`, `RLC_SPM_ACCUM_MODE`, `RLC_SPM_ACCUM_THRESHOLD`, and `RLC_SPM_ACCUM_SAMPLES_REQUESTED`.
- Lines after 35051 contain the masks for `RLC_RLCS_POWER_BRAKE_CNTL`, the following `RLC_RLCS_GENERAL_*` registers, `RLC_RLCS_GRBM_IDLE_BUSY_STAT`, and the rest of the RLCS block.
- Matching register offsets and base indices are outside this chunk in `gc_10_1_0_offset.h`; defaults are outside this chunk in `gc_10_1_0_default.h`.
- Actual register access order, polling timeouts, power-management policy, perf-counter event IDs, SRM/RLCV/SMU command encodings, interrupt ack/clear behavior, and firmware protocol meanings must be resolved from AMDGPU/KFD source or AMD hardware documentation.
- Numeric correctness cannot be independently proven from this slice alone because the generator input and hardware register specification are not present in the line range.


### chunk_0cbc6bd08f51_0015 lines 35052-37358

# Chunk Research: chunk_0cbc6bd08f51_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 35052-37358

## Scope

This chunk is a generated AMD GPU register bitfield header segment. It contains only C preprocessor definitions for `__SHIFT` and `_MASK` constants; there are no functions, structs, enums, executable statements, or local includes in this line range.

The chunk begins in the middle of the `RLC_RLCS_POWER_BRAKE_CNTL` register definition, continues through several RLC/RLCS general, idle, power, auxiliary, bootload, and interrupt status fields, marks the end of the RLC/RLCS decode region, then starts the `gc_pwrdec` address block. Most of the range is a large repeated CGTS/CGTT clock-gating and power-decode mask table for shader arrays, quads, WGPs, CUs, SIMD/SQ, LDS, TA/TD, and TCP units.

## APIs And Constants

The exported API is the macro namespace consumed by AMDGPU register access code. Each hardware register field is represented as either:

- `<REGISTER>__<FIELD>__SHIFT`, giving the low bit position.
- `<REGISTER>__<FIELD>_MASK`, giving the already-positioned mask value.

The RLC/RLCS portion includes:

- Tail mask definitions for `RLC_RLCS_POWER_BRAKE_CNTL`: `POWER_BRAKE`, `INT_CLEAR`, `MAX_HYSTERESIS`, `HYSTERESIS_CNT`, and `RESERVED`.
- Six full-width general data registers, `RLC_RLCS_GENERAL_0` through `RLC_RLCS_GENERAL_5`, each exposing `DATA` at shift `0x0` with mask `0xFFFFFFFFL`.
- `RLC_RLCS_GRBM_IDLE_BUSY_STAT`, with idle/busy state and change bits for GRBM/RLC GC status and SDMA0/SDMA1.
- `RLC_RLCS_GRBM_IDLE_BUSY_INT_CNTL`, with SDMA busy interrupt clear bits.
- `RLC_RLCS_CMP_IDLE_CNTL` and `RLC_RLCS_POWER_BRAKE_CNTL_TH1`, both carrying interrupt clear, status/enable, max hysteresis, hysteresis count, and reserved fields.
- `RLC_RLCS_AUXILIARY_REG_1` through `_4`, each defining an 18-bit `ADDR` field and upper reserved bits.
- Single-bit controls for `RLC_RLCS_SPM_SQTT_MODE`, `RLC_RLCS_CP_DMA_SRCID_OVER`, and `RLC_RLCS_MP1_RLC_DOORBELL_CTRL`.
- `RLC_RLCS_UTCL2_CNTL`, including `MTYPE_NO_PTE_MODE`, GPA/VF override enables, GPA/VF override values, and reserved bits.
- `RLC_RLCS_BOOTLOAD_ID_STATUS1` and `RLC_RLCS_BOOTLOAD_ID_STATUS2`, mapping bootload IDs 0-31 and 32-63 to one bit each.
- `RLC_RLCS_EDC_INT_CNTL`, with `EDC_EVENT_INT_CLEAR`.

The `gc_pwrdec` portion starts at line 35305 and includes:

- Four quad-level state-machine control registers: `CGTS_SA0_QUAD0_SM_CTRL_REG`, `CGTS_SA0_QUAD1_SM_CTRL_REG`, `CGTS_SA1_QUAD0_SM_CTRL_REG`, and `CGTS_SA1_QUAD1_SM_CTRL_REG`. They share fields for sequence delays, mask/base/mode controls, override and light-sleep override, MGCG enable, clock-enable mode, software clock-enable, and clock-enable delay.
- Four quad monitor-delay registers, one per SA/quad combination, with `OFF_MONITOR_DELAY` and `ON_MONITOR_DELAY`.
- CGTS readback/control registers: `CGTS_RD_CTRL_REG` selects row/register muxes and `CGTS_RD_REG` exposes full-width `READ_DATA`.
- TCC disable masks for `CGTS_TCC_DISABLE` and `CGTS_USER_TCC_DISABLE`, each split into `HI_TCC_DISABLE` and `TCC_DISABLE`.
- `CGTS_STATUS_REG`, exposing MGCG enabled bits and 2-bit clock-gating status fields for SA0/SA1 quad0/quad1.
- `CGTT_SPI_CGTSSM_CLK_CTRL`, exposing group override bits `GRP3_OVERRIDE` through `GRP0_OVERRIDE`.
- Repeated WGP/CU control registers for `SA0` and `SA1`, WGP groups `00`, `01`, `02`, `10`, and `11`, CUs `CU0` and `CU1`, and subregisters `SIMD0_CTRL_REG`, `SIMD1_CTRL_REG`, `TATD_CTRL_REG`, and `TCP_CTRL_REG`.

The repeated WGP/CU register patterns are consistent:

- `SIMD0_CTRL_REG` covers `SIMD0` and `SQ0` fields. For `CU0` instances it also includes `SQC` fields; for `CU1` instances in this chunk it only includes `SIMD0` and `SQ0`.
- `SIMD1_CTRL_REG` covers `SIMD1` and `SQ1` fields. For `CU0` instances it also includes `LDS` fields; for `CU1` instances in this chunk it only includes `SIMD1` and `SQ1`.
- `TATD_CTRL_REG` covers `TA` and `TD`.
- `TCP_CTRL_REG` covers `TCPF` and `TCPI`.
- Each unit field has a value nibble plus override, busy override, light-sleep override, and SIMD-busy override masks where applicable.

The final visible register, `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG`, begins at line 37350 but is incomplete in this chunk; only its first eight shift definitions are present.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that other C code can combine with register read/write helpers.

The only structural flow is the order of generated definitions:

1. Complete the tail of `RLC_RLCS_POWER_BRAKE_CNTL`.
2. Define RLC/RLCS general, status, interrupt, power, auxiliary, bootload, and EDC bitfields.
3. End the RLC/RLCS decode section via the `//RLC_RLCS_DEC_END` marker.
4. Enter `// addressBlock: gc_pwrdec`.
5. Define quad-level CGTS controls, status/readback controls, and SPI clock override fields.
6. Emit repeated per-SA/per-WGP/per-CU control-register bitfields.
7. Stop mid-register at the start of the next WGP block.

## State

This header does not allocate or mutate C state. Its effective state is the set of macro bindings visible after preprocessing. Those bindings are global within any translation unit that includes this header, subject to normal include-order and macro-redefinition rules.

The hardware state represented by the macros is register state outside the source file. The names indicate controls and statuses for:

- RLC/RLCS idle, interrupt-clear, power-brake, bootload-ID-loaded, auxiliary-address, SQTT mode, CP DMA source-ID override, UTCL2 override, MP1 doorbell, and EDC interrupt behavior.
- CGTS/CGTT clock-gating and power-decode controls across shader arrays/quads/WGPs/CUs.
- Per-unit override and busy/light-sleep/SIMD-busy override fields for SIMD, SQ, SQC, LDS, TA, TD, TCPF, and TCPI blocks.

## Dependencies

The definitions depend on adjacent generated AMD register headers for the corresponding register offsets and related constants. In this ASIC register family, `_sh_mask.h` files typically pair with headers that define register addresses and base indices; this chunk only supplies field shifts and masks.

Downstream users must know:

- Which register address macro pairs with each field macro.
- Whether the register is read-only, write-only, write-one-to-clear, or read/write.
- Whether reserved masks must be preserved across writes.
- Which ASIC/IP version and harvesting configuration make each WGP/CU/SA register valid.

The macro values also depend on the hardware spec or generation script that produced this file. No validation logic is present in the header itself.

## Risks And Edge Cases

- The chunk starts at mask definitions for `RLC_RLCS_POWER_BRAKE_CNTL`; its `__SHIFT` definitions are in a preceding chunk. Consumers need both pieces from the full header.
- The chunk ends after `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG__SQ0_BUSY_OVERRIDE__SHIFT`; the masks and remaining fields for that register continue later.
- Reserved-field masks are exposed as normal macros. Code that writes full register values must avoid unintentionally changing reserved bits unless the hardware programming model explicitly allows it.
- Several fields are named `*_INT_CLEAR`; these may be write-one-to-clear or otherwise side-effectful in hardware. The header only gives bit positions and masks, not access semantics.
- Bootload ID status fields define one bit per ID across two 32-bit registers. Off-by-one mistakes are easy when translating between ID numbers and `STATUS1`/`STATUS2`.
- The CGTS per-WGP tables are highly repetitive. A copy/paste or generation error in one instance would be hard to detect by inspection, and downstream code may assume regularity across SA/WGP/CU coordinates.
- Some visible topology is partial: this range covers WGP groups `00`, `01`, `02`, `10`, and `11` for both SAs, then starts `SA0_WGP12`. The full set of valid WGPs is not determinable from this chunk alone.
- Masks use `L` suffixes and values up to `0xFFFFFFFFL`. On normal Linux kernel targets this is expected, but external parsers should treat them as unsigned 32-bit register masks rather than signed arithmetic constants.

## Unresolved Cross-Chunk References

- The `RLC_RLCS_POWER_BRAKE_CNTL` shift definitions precede line 35052.
- Register address definitions for all RLC/RLCS and CGTS/CGTT registers are outside this `_sh_mask.h` line range, likely in a paired offset header.
- Accessor code that uses these masks, such as AMDGPU RLC, clock-gating, power-management, debug, or register dump paths, is outside this chunk.
- The meaning of RLC, RLCS, GRBM, SDMA, UTCL2, MP1, CGTS, CGTT, MGCG, WGP, CU, SIMD, SQ, SQC, LDS, TATD, TCP, TCC, and related hardware acronyms is not defined in this header segment.
- The complete `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG` definition continues after line 37358.


### chunk_87f03f6056d8_0016 lines 37359-39673

# Chunk Research: chunk_87f03f6056d8_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 37359-39673

## Scope

This chunk is a generated-style register bitfield mask header slice for AMD GC 10.1.0. It contains no functions, structs, enums, executable statements, or local include directives. Its API surface is the set of preprocessor constants that name register fields, their bit shifts, and their masks. Consumers include this header together with the matching offset/header files and use the constants to compose or extract 32-bit MMIO register values.

The chunk begins in the middle of `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG`: the comment and early `SIMD0`/`SQ0` shift definitions are immediately before line 37359, while this range starts at `SQ0_LS_OVERRIDE__SHIFT` and continues through the masks for that register. The chunk ends after `GRBM_GFX_INDEX_SR_DATA__SE_BROADCAST_WRITES_MASK`; the next register group, `GRBM_GFX_CNTL_SR_SELECT`, starts just after the requested range.

## APIs and Register Groups

The exported API is a dense list of macros following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: the least-significant bit index for a field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for the field in the register value.

Main groups visible in this chunk:

- `CGTS_SA*_WGP12_CU*_..._CTRL_REG` at lines 37359-37725. These define clock/test status control fields for WGP12 across shader arrays `SA0` and `SA1`, compute units `CU0` and `CU1`, and per-CU control registers for `SIMD0`, `SIMD1`, `TATD`, and `TCP`. The fields expose per-block state bits and override controls such as `SIMD*`, `SQ*`, `SQC`, `LDS`, `TA`, `TD`, `TCPF`, and `TCPI`, with common `*_OVERRIDE`, `*_BUSY_OVERRIDE`, `*_LS_OVERRIDE`, and `*_SIMDBUSY_OVERRIDE` controls.
- `CGTT_*_CLK_CTRL` and related clock-gating controls at lines 37726-39457. These define fine-grained clock-gating and override controls for graphics pipeline blocks such as SPI, PC, BCI, VGT, IA, WD, GS/NGG, PA, SC, SQ/SQG, SX, TD, TA, TCPI/TCI, GDS, DB, CB, GL2C/GL2A, CP/CPF/CPC/RLC, RMI, TCPF, GCR, UTCL1, GCEA, CAC, GRBM, GL1C/GL1A, CHC/CHCG/CHA, GUS, and PH. Most share `ON_DELAY`, `OFF_HYSTERESIS`, stall override fields, soft override fields, and register/global override bits.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL` at lines 38225-38239. These expose `FORCE_WGP_ON_SA0` and `FORCE_WGP_ON_SA1` masks over the lower and upper 16 bits, allowing per-shader-array WGP force-on control.
- `addressBlock: gc_hypdec` starts at line 39460. This marks a new register block covering command processor and hypervisor decode related registers.
- CP microcode/RAM access fields at lines 39461-39493, including `CP_PFP_UCODE_ADDR/DATA`, `CP_ME_RAM_RADDR/WADDR/DATA`, `CP_CE_UCODE_ADDR/DATA`, and `CP_MEC_ME{1,2}_UCODE_ADDR/DATA`. These macros define address/data fields for firmware or RAM loading paths.
- CP instruction-cache base/control/op fields at lines 39494-39589 for `PFP`, `ME`, `CE`, and `CPC`. Base registers split address into low/high fields, control registers expose `VMID`, `ADDRESS_CLAMP`, `EXE_DISABLE`, and `CACHE_POLICY`, and op registers expose invalidate/prime/status bits.
- MES instruction/data memory, local aperture, and bounds fields at lines 39590-39654. These include `CP_MES_IC_*`, `CP_MES_MI*`, `CP_MES_DC_*`, `CP_MES_MD*`, `CP_MES_LOCAL_*`, `CP_MES_LOCAL_APERTURE`, and `CP_MES_*BOUND_*` masks.
- `GFX_PIPE_PRIORITY` and `GRBM_GFX_INDEX_SR_*` at lines 39655-39673. These define high-priority pipe selection and indexed GRBM state-restore selection/data fields, including instance, shader-array, shader-engine indexes, and broadcast-write bits.

## Control Flow

There is no runtime control flow in this range. At compile time, the C preprocessor makes these constants available to driver C files. Runtime behavior emerges only when consumers combine these constants with register access helpers, for example by shifting field values into place, masking field values out of MMIO reads, or setting override bits before writing registers.

The chunk's logical flow is register-table order, not execution order:

1. Finish the WGP12 `CGTS` per-CU control register definitions.
2. Define many graphics clock-gating and clock-test controls.
3. Switch to the `gc_hypdec` address block.
4. Define CP firmware/RAM, instruction-cache, MES memory, pipe priority, and GRBM indexed state fields.

## State Model

The macros describe hardware register state, but store no software state themselves.

- `CGTS_*` fields model per-WGP/per-CU hardware block state and override controls. The repeated bit layout indicates packed status/control fields for SIMD, SQ, SQC/LDS, TA/TD, and TCP sub-blocks.
- `CGTT_*` fields model clock-gating state knobs. `ON_DELAY` and `OFF_HYSTERESIS` fields tune gating timing; `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `CORE*_OVERRIDE`, `GRP*_OVERRIDE`, `REG_OVERRIDE`, and similarly named bits force or bypass automatic gating/stalling behavior for specific graphics units.
- `SQ_*_CLK_CTRL` fields model force-on masks for WGPs in `SA0` and `SA1`.
- CP/MES fields model firmware and command processor state: microcode addresses/data, ME RAM addressing/data, instruction-cache base addresses, cache operation bits, MES instruction/data/local memory windows, aperture selection, and memory bounds.
- `GRBM_GFX_INDEX_SR_DATA` fields model indexed addressing/broadcast behavior across instances, shader arrays, and shader engines.

## Dependencies and Consumers

This header depends on its generated naming contract and the matching register address/default headers for GC 10.1.0. The constants here are meaningful only when paired with corresponding `mm...` or `reg...` register address macros from sibling AMD ASIC register headers.

Known direct include sites for this full header include AMDGPU and AMDKFD GC 10-era code such as `gfx_v10_0.c`, `amdgpu_amdkfd_gfx_v10.c`, `kfd_mqd_manager_v10.c`, `kfd_packet_manager_v9.c`, `kfd_device_queue_manager_v10.c`, `gfxhub_v2_0.c`, `nv.c`, `sdma_v5_0.c`, and `mxgpu_nv.c`. This chunk does not itself reveal which of its specific macros are consumed in those files; many generated register masks may exist for completeness even when not referenced by the in-tree driver.

The macros also depend on standard bitfield usage discipline in consumers: field values must be shifted by the matching `__SHIFT`, constrained by the matching `_MASK`, and written only to hardware/register contexts where the named register exists for GC 10.1.0.

## Risks

- The chunk starts and ends on register-group boundaries only partially. `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG` is incomplete at the beginning, and `GRBM_GFX_INDEX_SR_DATA` is complete but the adjacent GRBM groups continue after the chunk.
- Because this is a generated hardware contract, incorrect masks or shifts can silently program the wrong hardware bits. This is especially risky for clock-gating overrides, CP/MES memory windows, cache invalidation/priming controls, and GRBM broadcast-write fields.
- Many registers share very similar layouts with small differences. Copy/paste or generation errors would be hard to detect by visual inspection, particularly among `CGTT_*` groups and repeated CP cache-control groups.
- Several fields are named `RESERVED`, `UNUSED`, `SPARE`, or expose broad full-register masks. Consumers should avoid writing reserved/spare bits unless the hardware programming guide or generator output explicitly requires it.
- `_MASK` literals are suffixed with `L`; their exact signedness/width depends on C compilation model, although Linux builds normally handle these 32-bit register masks consistently. Consumers should still use unsigned register-value types when composing values.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of `CGTS_SA0_WGP12_CU0_SIMD0_CTRL_REG`, including its comment and early `SIMD0`/`SQ0` shift definitions before line 37359.
- Earlier chunks define the same `CGTS` pattern for WGPs and shader arrays before WGP12. Whole-file analysis should compare this chunk's WGP12 macros against adjacent WGP definitions to identify generation consistency or topology assumptions.
- The following chunk continues after `GRBM_GFX_INDEX_SR_DATA` with `GRBM_GFX_CNTL_SR_SELECT`, `GRBM_GFX_CNTL_SR_DATA`, and later register groups. The GRBM state-restore interface is therefore only partially visible here.
- Matching register offset/default headers are not in this chunk. To understand actual MMIO addresses, reset values, and register block layout, merge research must correlate these masks with the corresponding GC 10.1.0 offset/default files.
- Runtime use sites are outside this chunk. The merged report should connect these masks to AMDGPU/AMDKFD register programming paths, especially clock-gating setup, CP firmware loading/cache control, MES setup, and GRBM indexing.


### chunk_3d21e57625af_0017 lines 39674-42355

# Chunk Research: chunk_3d21e57625af_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 39674-42355

## Scope

This chunk is a generated AMD GC 10.1.0 register bitfield mask header section. It contains C preprocessor constants for register field shifts and masks, using the local pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

There are no functions, types, executable statements, or in-file control branches. The API exposed by this chunk is a set of numeric bitfield definitions consumed by AMDGPU register access code when packing, unpacking, or preserving fields in GC, GRBM, RLC, SDMA, GCVM, CAC, and SPM MMIO registers.

## API Surface

The chunk begins with GRBM and CAM field definitions:

- `GRBM_GFX_CNTL_SR_SELECT` and `GRBM_GFX_CNTL_SR_DATA` expose small selector fields for indexed graphics-control state, including pipe, ME, VMID, and queue identifiers.
- `GRBM_CAM_INDEX`, `GRBM_HYP_CAM_INDEX`, `GRBM_CAM_DATA`, `GRBM_HYP_CAM_DATA`, and their `_UPPER` variants define CAM address and remap-address fields. The lower data registers split address/remap address into 16-bit halves, while upper registers expose only the upper two address bits.
- `GC_IH_COOKIE_0_PTR` defines a 20-bit interrupt-handler cookie pointer field.

The RLC GPU IOV and hypervisor-facing register group covers a large virtualization surface:

- VF enable/count fields, context size/location/offset fields, VM busy status registers, active function IDs, scheduler block metadata, scheduler data, and active-function bitmaps.
- Command/status registers such as `RLC_GPU_IOV_CFG_REG1` and `_REG2`, including command type, execute strobe, interrupt enable, current function ID, next function ID, and command status.
- RLCV and PACE timer controls/status, including timer enable, auto-rearm, interrupt clear, status, and synchronized enable/auto-rearm status bits.
- Doorbell status/set/clear masks for 31 VFs plus a PF bit, VF masks, virtualization reset requests, interrupt status/disable/force registers, and PACE interrupt force.
- Hypervisor semaphores 0-3 using 5-bit `CLIENT_ID` fields, RLC clock/busy controls, reset-vector exit bits, bootload size/address fields, IH cookie data/control, and RLC/SMU response registers.
- RLC microcode/checksum and memory access windows for GPM, PACE, GPU IOV, RLCV, RLCP, SRM DRAM/ARAM, scratch, and GTS offset registers.
- SDMA virtualization state from the RLC side, including SDMA0/SDMA1 preempted/saved/restored flags and SDMA busy status bitmaps.

Two SDMA hypervisor decoder address blocks are defined symmetrically:

- `gc_sdma0_sdma0hypdec` provides `SDMA0_UCODE_ADDR/DATA`, VM context address low/high fields, active function ID fields, VM context control, virtual reset request, VF enable, context register type bitmaps, and `SDMA0_VM_CNTL`.
- `gc_sdma1_sdma1hypdec` mirrors the same API as `SDMA1_*`.
- The context-register type bitmaps enumerate which SDMA graphics-ring and mid-command context registers belong to context save/restore categories, including RB controls/base/RPTR/WPTR, IB controls/base/size, context status/control, doorbell/doorbell offset, CSA address, preempt, poll address, AQL control, minor pointer update, and mid-command data fields.

The `gc_gcvmsharedhvdec` block defines shared virtualization memory-management fields:

- `GCMC_VM_FB_SIZE_OFFSET_VF0` through `_VF31` expose per-VF 16-bit framebuffer size and 16-bit framebuffer offset fields.
- IOMMU/MARC controls define global MARC enable, four MARC base low/high pairs, four MARC relocation low/high pairs, four MARC length low/high pairs, and per-MARC enable/readonly bits on relocation-low registers.
- `GCVM_IOMMU_CONTROL_REGISTER`, `GCVM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, and `GCVM_PCIE_ATS_CNTL` provide IOMMU enable, performance optimization enable, STU, and ATC enable fields.
- `GCVM_PCIE_ATS_CNTL_VF_0` through `_VF_31` provide one ATC-enable bit per VF register.
- `GCUTCL2_CGTT_CLK_CTRL` defines clock-gating timing and override fields, and `GCMC_SHARED_ACTIVE_FCN_ID` exposes shared active VF ID/PF-VF selection bits.

The `gccacind` block covers graphics CAC and power/throttling instrumentation:

- PCC and PWRBRK stall-pattern controls define step intervals, begin/end steps, throttle pattern bit counts, instant throttle increment/decrement bits, and dither mode where present.
- Packed stall-pattern registers store 15-bit PCC/PWRBRK patterns in pairs, with final single-pattern registers for pattern 7.
- `GC_CAC_ID`, `GC_CAC_CNTL`, `GC_CAC_OVR_SEL`, and `GC_CAC_OVR_VAL` define CAC block/signal selection, force-disable, threshold, override selection, and override value fields.
- Many `GC_CAC_WEIGHT_*` registers define 16-bit per-signal weights for blocks such as BCI, CB/CBR, CP, DB/DBR, GDS, LDS, PA, PC, SC, SPI, SQ, SX/SXRB, TA, TCP, TD, RMI, EA, UTCL2 ATCL2/router/VML2/walker, CU, UTCL1, GE, PMM, GL2C, GUS, and PH.
- `GC_CAC_ACC_*` registers expose accumulated CAC counters for the same functional blocks. SQ counters are split into lower/upper register pairs, implying wider accumulator values than the single-register counters.
- `GC_CAC_OVRD_*` registers provide per-block override masks and values for many graphics blocks.
- Release/stall/PWRBRK LUT registers encode transition tables in packed 3-bit or 5-bit `FIRST_PATTERN_*` fields, split across ranges 1-8, 9-16, and 17-20 where needed.
- Fixed-pattern performance counters 1-10 expose 17-bit counter fields, and `HW_LUT_UPDATE_STATUS` reports done/error/error-step state for update tables 1-5.

The later indirect CAC and SPM blocks define:

- `secacind`: `SE_CAC_ID`, `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`, matching the global CAC selector/control/override shape for shader engine scope.
- `spmglbind`: global sample-delay registers for CPG, CPC, CPF, GDS, GCR, PH, GE, GUS, CHA/CHCG, ATCL2, VML2, SDMA0/1, GL2A0-3, GL2C0-15, EA0-15, and CHC0-3. Each uses a 6-bit `SAMPLEDELAY` field plus reserved upper bits.
- `spmind`: shader-engine and shader-array sample-delay registers for SPI, SQG, CBR, DBR, SA0 SX/PA/GL1/CB/DB/SC/RMI/GL1C blocks, and WGP00-WGP02 TA/TD/TCP instances. These also follow the 6-bit `SAMPLEDELAY` plus reserved upper-bit pattern.

The chunk ends at the first shift definition for `SE_SA0WGP02TCP1_SAMPLEDELAY`; that register's remaining reserved shift and mask definitions are outside the requested line range.

## Control Flow

No runtime control flow exists in this chunk. Hardware control flow is implied by field naming and by downstream MMIO users:

- RLC GPU IOV command registers imply a command lifecycle: select command type and function IDs, assert `CMD_EXECUTE`, optionally enable execute interrupt, then observe `CMD_STATUS` and interrupt/status registers.
- Timer registers imply enable, auto-rearm, interrupt-clear, and synchronized status paths for RLCV and PACE timers.
- Doorbell and interrupt registers provide status/set/clear/disable/force style flows, but write semantics are not encoded by the macros.
- VF reset and SDMA context flags imply virtualization save/restore/preempt/FLR state transitions that are driven by firmware or hypervisor-facing driver code.
- MARC/IOMMU/ATS registers imply address-translation setup ordering: program base/relocation/length fields, enable per-region bits and readonly attributes, then enable IOMMU/ATS features as appropriate.
- CAC and stall-pattern LUT fields imply a programming flow for selecting counters/signals, configuring weights or overrides, programming transition LUTs, and reading update status/performance counters.
- SPM sample-delay registers are passive timing configuration fields; the chunk exposes no sequencing around when sampling must be stopped or restarted.

## State And Data Model

The modeled state is hardware register state, not C heap or stack state. Important state groups include:

- Graphics register-broadcast targeting state via GRBM selector/data fields.
- CAM remapping state for normal and hypervisor CAM address/remap registers.
- RLC virtualization state: enabled VFs, active functions, scheduler state, VM busy bitmaps, doorbells, interrupts, reset requests, function transitions, semaphore owners, firmware response/status, and hypervisor reset/boot state.
- RLC and SDMA firmware/memory-window state: microcode addresses/data, IRAM/ARAM/DRAM/scratch windows, checksum registers, bootload address/size, and GTS offsets.
- SDMA0/SDMA1 per-engine virtualization state: active VF/PF identity, VM context base/control, VF enable, virtual reset request, context-save register membership, and VM control commands.
- Shared GCVM state: per-VF framebuffer aperture size/offset, MARC base/relocation/length windows, IOMMU/ATS enablement, clock-gating overrides, and shared active function identity.
- CAC/throttling state: signal selectors, thresholds, weights, accumulators, per-block overrides, stall/release/PWRBRK pattern transition LUTs, fixed-pattern counters, and LUT update status.
- SPM state: 6-bit sample-delay values across global, shader-engine, shader-array, and WGP-local performance-monitoring signal sources.

Most masks are 32-bit constants suffixed with `L`. Common layouts include 1-bit flags, 5-bit VF/function IDs, 6-bit sample delays, packed 16-bit size/offset or weight halves, packed 3-bit/5-bit LUT entries, and full 32-bit data/status/counter fields.

## Dependencies

This header chunk depends on the surrounding generated AMDGPU register ecosystem:

- Register address offsets are not defined in this chunk; callers need the matching GC 10.1.0 offset/address headers for MMIO register addresses.
- AMDGPU register helper macros/functions are expected to combine these `*_SHIFT` and `*_MASK` constants with raw register values.
- Correct use depends on GC 10.1.0 hardware documentation for reset values, write-one-to-clear behavior, self-clearing/strobe semantics, field units, and reserved-bit requirements.
- RLC/SDMA virtualization fields depend on firmware and hypervisor protocols that are not present in this generated mask header.
- CAC and SPM fields depend on performance/power management code that knows which indirect index windows, selectors, sampling modes, and update status bits correspond to these masks.
- Adjacent chunks are required for complete logical register groups at both boundaries.

## Risks

- Reserved fields are explicitly represented in many masks. Writers must preserve reserved bits unless the hardware guide says otherwise.
- Several command, interrupt, doorbell, reset, and status registers have set/clear/force naming, but this header does not encode whether fields are write-one-to-clear, write-one-to-set, level, pulse, sticky, or read-only.
- RLC GPU IOV command and function-ID fields can affect PF/VF scheduling and context ownership. Incorrect packing could target the wrong VF, transition the wrong function, or leave command execution ambiguous.
- Doorbell and interrupt masks use bitmaps where bit 31 often represents PF and lower bits represent VFs. Off-by-one errors can cross PF/VF isolation boundaries.
- SDMA context-reg type bitmaps classify context-save/restore register sets. Missing or extra bits can corrupt SDMA queue state across preemption or virtualization transitions.
- MARC and framebuffer aperture fields are split across low/high and size/offset registers. Partial updates or wrong alignment assumptions can create incorrect address translations or memory isolation failures.
- CAC weight/accumulator/override fields are dense and repetitive. Copy-paste mistakes between similarly named blocks can silently skew power accounting or throttling behavior.
- SPM sample-delay definitions are highly repetitive and share one layout; a caller still needs correct register addressing and block instance selection to avoid programming the wrong signal source.

## Unresolved Cross-Chunk References

- The source before line 39674 likely contains prior GC/GRBM register definitions and the file prologue/include guard; this chunk begins directly at `GRBM_GFX_CNTL_SR_SELECT`.
- `RLC_GPU_IOV_CFG_REG6` and `_REG8` are present here, while other numbered RLC GPU IOV config registers may be in adjacent chunks. The full configuration register sequence is not visible in this range.
- The chunk starts after some GRBM/GPU virtualization context and may depend on preceding address-block comments or register groups not included here.
- The SDMA0/SDMA1 hypervisor decoder blocks appear complete in this range, but their address offsets and any non-hypervisor SDMA register definitions are outside this chunk.
- CAC weight, accumulator, override, and LUT definitions may continue logically from generated metadata not present here; only masks/shifts within this line range were reviewed.
- `spmind` sample-delay definitions continue past line 42355. `SE_SA0WGP02TCP1_SAMPLEDELAY` is incomplete in this chunk because only its `SAMPLEDELAY__SHIFT` line is visible; the reserved shift and masks are expected in the next chunk.


### chunk_8a9ab04937bf_0018 lines 42356-44165

# Chunk Research: chunk_8a9ab04937bf_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 42356-44165

## Scope

This chunk is the tail of a generated AMD GC 10.1.0 register shift/mask header. It contains only preprocessor constants and comments; there are no C functions, types, runtime branches, or executable statements. The chunk starts mid-definition for `SE_SA0WGP02TCP1_SAMPLEDELAY`, continues through additional shader-engine sample-delay masks, defines `sqind` wave debug/status bitfields, defines `didtind` dynamic current/thermal throttling bitfields for SQ/DB/TD/TCP blocks, then closes the header with `#endif`.

## APIs and Constants

The public API surface is a large set of `#define` macros following the local generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field lsb.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a 32-bit literal with an `L` suffix.

Primary register groups in this chunk:

- `SE_*_SAMPLEDELAY`: per-shader-engine/sample-array/WGP sample delay field definitions. Each visible complete register has `SAMPLEDELAY` at shift `0x0` with mask `0x0000003F`, and `RESERVED` at shift `0x6` with mask `0xFFFFFFC0`.
- `SQ_*` under `addressBlock: sqind`: shader queue wave debug and wave state registers such as `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_LOCAL`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID_LEGACY`, allocation/status registers, program counter/instruction registers, TTMP/data registers, and interrupt word registers.
- `DIDT_{SQ,DB,TD,TCP}_*` under `addressBlock: didtind`: repeated DIDT control, stall, tuning, MPD scale, stall-release, weight, electrical design current (EDC), threshold, delay, status, overflow, rolling power delta, and PCC performance counter masks for SQ, DB, TD, and TCP units.
- Final event counters: `DIDT_SQ_STALL_EVENT_COUNTER`, `DIDT_DB_STALL_EVENT_COUNTER`, `DIDT_TD_STALL_EVENT_COUNTER`, and `DIDT_TCP_STALL_EVENT_COUNTER`, each exposing a full-width `DIDT_STALL_EVENT_COUNTER` field.

The macros are likely consumed by AMDGPU register access helpers and field packing/extraction macros elsewhere, usually together with address headers that define the corresponding register offsets.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time structure is the preprocessor:

- Sequential `#define` constants.
- Comment anchors naming each hardware register.
- The final `#endif`, which closes a header guard or preprocessor condition opened before this chunk.

The implied usage flow is external: driver code reads or writes a register address, combines values using these masks/shifts, and preserves or ignores reserved bits according to the mask definitions.

## State and Data Model

This chunk models hardware register state as 32-bit bitfields:

- `SAMPLEDELAY` registers expose a 6-bit programmable sample delay and mark bits 6-31 as reserved.
- `SQ_WAVE_*` registers describe per-wave execution/debug state, including wave mode flags, halt/valid/trap/barrier state, trap status, wave identity fields, GPR/LDS allocation, instruction-buffer counters, program counter words, instruction words, TTMP registers, `M0`, `EXEC`, flat scratch, and XNACK masks.
- `SQ_INTERRUPT_WORD_*` registers expose interrupt/error/wave fields for shader queue interrupt reporting.
- `DIDT_*_CTRL0/1/2/3` registers encode throttling enables, max/min power thresholds, power scaling, phase and interval controls, stall pattern selection, level combination enables, and forced/delayed stall control.
- `DIDT_*_STALL_PATTERN_*` and `DIDT_*_EDC_STALL_PATTERN_*` split stall patterns across paired 15-bit fields and a final single field.
- `DIDT_*_MPD_SCALE_FACTOR` packs multiple 4-bit MPD ratio/scale levels across the full word.
- `DIDT_*_WEIGHT0_3`, `WEIGHT4_7`, and `WEIGHT8_11` pack four 8-bit weights per register.
- `DIDT_*_EDC_*` registers represent EDC enable/configuration, thresholds, timer period, throttle control, per-unit stall delays, status, overflow, rolling power delta, and PCC perf counter state.

Most DIDT layouts repeat across SQ, DB, TD, and TCP with unit-specific field suffixes for stall delay lanes. One visible asymmetry is that `DIDT_DB_EDC_STALL_DELAY_1` only covers DB0-DB1 plus unused bits, while SQ/TD/TCP expose delay groups for lanes 0-9 across three delay registers.

## Dependencies

Visible dependencies and coupling points:

- Register address definitions are not in this chunk. The mask header must be paired with GC 10.1.0 offset/address headers for actual MMIO access.
- The `addressBlock: sqind` and `addressBlock: didtind` comments indicate indexed register spaces; callers need the correct index programming path before reading or writing these registers.
- External helper macros/functions are expected to use the `*_MASK` and `*__SHIFT` constants for bitfield insertion and extraction.
- The file is generated-style hardware metadata; correctness depends on the upstream ASIC register database and must stay synchronized with matching address headers and driver logic for GC 10.1.0.

## Risks and Edge Cases

- The line range begins in the middle of `SE_SA0WGP02TCP1_SAMPLEDELAY`: its comment and `SAMPLEDELAY__SHIFT` line are outside the chunk. A merged report should avoid treating that first visible register as fully described by this chunk alone.
- The chunk ends with `#endif`; the opening guard or conditional is outside this chunk. Any parser or migration that extracts only this range must account for the unmatched closing directive.
- These macros are purely textual and untyped. Incorrect use of masks without shifting, or shifting without masking, can silently corrupt adjacent hardware fields.
- Reserved masks are explicitly defined for many sample-delay registers. Driver writes should preserve reserved bits unless hardware documentation says a full register write is safe.
- Repeated DIDT layouts invite copy/paste or generated-name mistakes. The DB delay register layout differs from SQ/TD/TCP, so code that assumes uniform lane counts across all blocks can misprogram DB EDC delay fields.
- Full-width fields such as thresholds, rolling power delta, PCC perf counters, and stall event counters have `0xFFFFFFFF` masks; callers cannot distinguish subfields using this header alone.

## Unresolved Cross-Chunk References

- The missing start of `SE_SA0WGP02TCP1_SAMPLEDELAY` is in the preceding chunk.
- Earlier shader-engine/sample-delay register families likely define the same pattern for preceding SE/SA/WGP units.
- The register address macros, block index selection code, and MMIO helpers that consume these masks are outside this chunk.
- The header guard or conditional opened before this range is outside this chunk and closed by the visible `#endif`.

