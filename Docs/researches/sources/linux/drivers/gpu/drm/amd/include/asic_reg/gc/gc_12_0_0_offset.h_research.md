# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5e396f15e008_0001: lines 1-2490
- chunk_08ca89d93128_0002: lines 2491-4980
- chunk_d36b208c0ec0_0003: lines 4981-7473
- chunk_81cf634bce70_0004: lines 7474-9957
- chunk_13ca5715c310_0005: lines 9958-11061

## Synthesized Findings

### chunk_5e396f15e008_0001 lines 1-2490

# Chunk Research: chunk_5e396f15e008_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 1-2490

## Scope

This chunk is the opening slice of a generated AMD GC 12.0.0 register offset header. It contains the MIT-style AMD copyright/license block, the file include guard `_gc_12_0_0_OFFSET_HEADER`, address-block comments, and 2,393 visible `#define` lines. The range has no functions, structs, enums, executable statements, inline control flow, or include directives.

The visible API is a list of register offset macros and companion `*_BASE_IDX` macros. The register offset values are internal offsets used by AMDGPU SOC15 register access helpers; the base index selects which GC base-address slot in `adev->reg_offset` should be combined with that offset. This chunk starts at the beginning of the file with `regSDMA0_DEC_START` and ends in the middle of the `gc_gfx_cpwd_cpwd_pfonly_gccacdec` block at `regPWRBRK_STALL_PATTERN_3_4`, so the final block continues in the next chunk.

## Address Blocks Covered

The chunk covers these generated address-block sections:

- Lines 28-935: `gc_gfx_cpwd_sdma0_sdmadec`, base address `0x4980`, SDMA0 decoder/global registers and queue 0 through queue 7 register banks.
- Lines 936-961: `gc_gfx_cpwd_sdma0_sdmahypdec`, base address `0x3e200`, SDMA0 virtualization/hypervisor context and instruction-cache controls.
- Lines 962-967: `gc_gfx_cpwd_sdma0_sdmapspdec`, base address `0x3f200`, SDMA0 PSP reset-address offset.
- Lines 968-987: `gc_gfx_cpwd_sdma0_sdmaperfsdec`, base address `0x37880`, SDMA0 performance counter config/select registers.
- Lines 988-1003: `gc_gfx_cpwd_sdma0_sdmaperfddec`, base address `0x35980`, SDMA0 performance counter result registers.
- Lines 1004-1009: `gc_gfx_cpwd_sdma0_sdmapwrdec`, base address `0x3c430`, SDMA0 clock-gating control.
- Lines 1010-1917: `gc_gfx_cpwd_sdma0_sdmadec:1`, base address `0x6180`, SDMA1 counterpart of the SDMA decoder/global/queue banks.
- Lines 1918-1943: `gc_gfx_cpwd_sdma0_sdmahypdec:1`, base address `0x3e280`, SDMA1 virtualization/hypervisor controls.
- Lines 1944-1949: `gc_gfx_cpwd_sdma0_sdmapspdec:1`, base address `0x3f340`, SDMA1 PSP reset-address offset.
- Lines 1950-1969: `gc_gfx_cpwd_sdma0_sdmaperfsdec:1`, base address `0x378b0`, SDMA1 performance counter config/select registers.
- Lines 1970-1985: `gc_gfx_cpwd_sdma0_sdmaperfddec:1`, base address `0x359b0`, SDMA1 performance counter result registers.
- Lines 1986-1991: `gc_gfx_cpwd_sdma0_sdmapwrdec:1`, base address `0x3c434`, SDMA1 clock-gating control.
- Lines 1992-2081: `gc_gfx_cpwd_cpwd_grbmdec`, base address `0x8000`, GRBM status, soft reset, trap, error, scratch, and interface registers.
- Lines 2082-2203: `gc_gfx_cpwd_cpwd_cpdec`, base address `0x8200`, CP/CPC/CPF status, debug, busy/stall, ring pointer, queue threshold, and violation-address registers.
- Lines 2204-2239: `gc_gfx_cpwd_cpwd_padec`, base address `0x8800`, PA/VGT/GE/WD/IA UTCL1 status and pipeline control registers.
- Lines 2240-2403: `gc_gfx_cpwd_cpwd_shdec`, base address `0xb000`, compute dispatch, program, resource, VMID, static thread-management, user-data, tunnel/end, and SH reserved registers.
- Lines 2404-2409: `gc_gfx_cpwd_cpwd_rasdec`, base address `0xce00`, a RAS GE signature register.
- Lines 2410-2490: start of `gc_gfx_cpwd_cpwd_pfonly_gccacdec`, base address `0x2eb40`, GC CAC/EDC/throttle/stall-pattern registers. This block continues after the chunk.

## APIs And Data Contract

The exported API is purely preprocessor-based. Each register name has this shape:

- `regNAME`: a numeric register offset, such as `regSDMA0_CNTL 0x000d`, `regGRBM_STATUS 0x0da4`, `regCP_CPC_STATUS 0x0e24`, or `regCOMPUTE_PGM_RSRC1 0x1bb2`.
- `regNAME_BASE_IDX`: the base-address table index to use with the offset, commonly `0` for the main GC aperture and `1` for the higher SDMA hypervisor/perf/power and GC CAC regions.

Consumers pass these tokens to AMDGPU register helpers, including `SOC15_REG_ENTRY`, `SOC15_REG_ENTRY_STR`, `RREG32_SOC15`, `WREG32_SOC15`, and in SDMA code to helper functions that add an instance offset before using `RREG32`/`WREG32`. The matching `gc_12_0_0_sh_mask.h` header supplies bitfield masks and shifts; this file only says where the register is, not what each bit means.

The SDMA queue register banks are generated as repeated fixed-layout groups. For each queue, the visible contract includes ring-buffer control/base/read/write pointer registers, indirect-buffer registers, doorbell registers, CSA address registers, scheduling/preemption/context status, mid-command state, MQD base/control, dequeue request, and context status. This regular naming is important because SDMA code can use a queue number or instance number to choose related registers.

Some macros are aliases to the same offset. For example, in the CP block `regCP_RB0_RPTR` and `regCP_RB_RPTR` both map to `0x0f60`. In the compute block, destination-enable and static-thread-management names for shader engines share offsets such as `regCOMPUTE_DESTINATION_EN_SE0` and `regCOMPUTE_STATIC_THREAD_MGMT_SE0` at `0x1bb6`. These aliases encode hardware naming compatibility rather than duplicate storage.

## Control Flow

There is no local runtime control flow. Runtime behavior emerges when driver code includes this header and uses the macros in register access paths:

1. The consumer selects a hardware IP block, instance, and register token.
2. SOC15 or SDMA-specific helpers combine `adev->reg_offset[GC_HWIP][...][BASE_IDX]` with the `reg*` offset, sometimes adding an SDMA instance delta.
3. The driver reads, writes, or read-modify-writes the resulting MMIO address.
4. Hardware state changes in SDMA, GRBM, CP, PA/GE, shader/compute dispatch, RAS, or GC power/throttle blocks.

`sdma_v7_0.c` shows one concrete pattern: it includes this header, defines `SDMA1_REG_OFFSET 0x600`, and routes hypervisor-decoder offsets through base index `1` while normal SDMA offsets use base index `0`; `sdma_v7_0_get_reg_offset()` then adds the SDMA1 offset for instance 1. `gfx_v12_0.c` shows another pattern: GRBM and CP status macros from this chunk are used in debug register lists and idle polling through `RREG32_SOC15(GC, 0, regGRBM_STATUS)`.

## State And Semantics

The state described here is hardware register address state, not C storage. The macros identify MMIO locations for:

- SDMA engine control, firmware revision, power/cache/chicken bits, timestamps, watchdogs, queue reset/status, UTCL1 invalidation/XNACK/status, invalid address logging, scratch RAM, interrupts, context switching, MQD state, ring pointers, IB state, doorbells, and AQL/context status.
- SDMA virtualization and microcontroller-related state, including VM context bounds, active function ID, virtual reset, VM control, MCU control, and instruction-cache base/op/control.
- SDMA performance and power state, including counter config/select/result registers and SDMA clock gating controls.
- GRBM global graphics status, per-SE status, soft reset, clock gating, read/write error state, trap registers, scratch registers, and UTCL2 invalidation range.
- CP/CPC/CPF command processor status/debug/busy/stall state, command/data windows, ring read pointer aliases, queue thresholds, and privilege violation addresses.
- PA/GE/VGT/WD/IA pipeline and UTCL1 status/control state.
- Compute dispatch state, including dispatch dimensions, starts/restarts, thread counts, program GPU address, dispatch packet/scratch addresses, resources, VMID, static thread management, user data registers, dispatch tunnel/end, and wave restore/relaunch controls.
- RAS signature and the beginning of GC CAC/EDC/throttle/stall-pattern state.

The `*_BASE_IDX` values are part of the state contract because they determine the MMIO aperture used for a register. A numerically correct offset with the wrong base index can target the wrong physical address.

## Dependencies

This chunk depends on AMDGPU's generated-register naming conventions and SOC15 register access infrastructure. Visible consumers in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, which includes this header and uses GRBM/CP/compute-facing macros in register lists and idle/status reads.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c` and `sdma_v7_1.c`, which include this header for SDMA status/control/queue register offsets.
- SoC support files such as `soc24.c`, which place macros like `regGRBM_STATUS` and `regCP_CPC_STATUS` into register dump/reset tables.
- The paired `gc_12_0_0_sh_mask.h` header, needed whenever consumers manipulate bitfields rather than whole registers.
- Firmware, queue, IRQ, and ring-management code that uses the SDMA and CP registers named here, even though the sequencing logic is outside this header.

The register values appear generated from an external ASIC register specification. That generator and hardware specification are not present in this chunk, so semantic authority for register access permissions, reset values, side effects, and reserved address holes is external.

## Risks And Edge Cases

- Generated offset headers are brittle: a one-value edit can silently redirect MMIO reads or writes. There are no compile-time assertions in this chunk proving offsets or base indices against hardware tables.
- The `regSDMA1_*` decoder block mostly mirrors `regSDMA0_*` with a `0x600` offset. Consumer code also adds instance deltas in SDMA helpers, so code must not double-apply an instance offset when using already-instanced macros.
- Base index `0` versus `1` is easy to misuse. SDMA hypervisor/perf/power and GC CAC registers in this chunk use base index `1`, while many regular GC/SDMA/GRBM/CP/compute registers use base index `0`.
- Several register names are aliases for the same offset. This is useful for compatibility, but consumers must understand whether two names denote the same physical register before assuming independent state.
- The header does not encode access type. Status, read-only, write-one-to-clear, self-clearing, reset, power, throttle, and trap registers all look like simple offsets here.
- The header does not encode sequencing requirements. SDMA queue reset/preemption, GRBM soft reset, CP ring state, compute dispatch programming, and GC EDC/throttle controls likely require ordering and polling rules in consumer code.
- The chunk cutoff leaves `regPWRBRK_STALL_PATTERN_3_4` without its companion `regPWRBRK_STALL_PATTERN_3_4_BASE_IDX` inside this range, so a chunk-local consumer list would be incomplete at the boundary.

## Unresolved Cross-Chunk References

- The next chunk is required for the rest of `gc_gfx_cpwd_cpwd_pfonly_gccacdec`, starting with `regPWRBRK_STALL_PATTERN_3_4_BASE_IDX` at line 2491 and continuing through later PWRBRK/DIDT/CAC/power-related registers.
- Later chunks are needed for the remainder of the full 11,061-line header, including additional GCVM, CP queue, shader, graphics, texture, cache, and other GC 12.0.0 address blocks not visible here.
- The paired shift/mask header is needed to interpret fields within the registers named here. This chunk alone cannot determine bit positions, masks, default values, or legal values.
- Consumer sequencing lives outside the chunk. Correct runtime order for SDMA enable/reset/trap, CP/GRBM idle polling, compute dispatch programming, and GC power/throttle programming must be researched in the driver C files.
- The generated source specification is not visible. Any reconciliation of suspicious aliases, gaps, or base-index choices requires the generator output contract or AMD hardware register database.


### chunk_08ca89d93128_0002 lines 2491-4980

# Chunk Research: chunk_08ca89d93128_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 2491-4980

## Scope

This chunk is a generated AMD GC 12.0.0 register-offset header segment. It contains only C preprocessor constants and address-block comments; there are no functions, structs, enums, local includes, branches, loops, or executable statements.

The range starts inside `gc_gfx_cpwd_cpwd_pfonly_gccacdec` from the prior chunk, at `regPWRBRK_STALL_PATTERN_3_4_BASE_IDX`, and then covers the tail of GC CAC/throttle/EDC/DIDT/power-brake definitions. It proceeds through EA, GCR/PMM, UTCL2/GCVM shared and per-context registers, CP graphics and HQD blocks, PF/VF and PF-only CP/GCR blocks, GFX user registers, and the beginning of the CP RS64/MES/MEC block. The chunk ends mid-pair at `regCP_MEC_GP1_HI`; its `_BASE_IDX` macro is outside the requested range.

The visible slice has 2,402 `#define reg...` lines: 1,201 register offset macros and 1,201 `_BASE_IDX` macros. The equal count is incidental because the first visible line is a base-index macro whose offset is in the previous chunk, while the last visible line is an offset macro whose base-index macro is in the next chunk.

## APIs And Definitions

The public API surface is the generated macro namespace:

- `reg<REGISTER>` offset constants, such as `regGC_CAC_IND_INDEX 0x1bce`, `regGCVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32 0x1628`, `regCP_HQD_ACTIVE 0x1fab`, and `regCP_MES_PRGRM_CNTR_START 0x2800`.
- Matching `reg<REGISTER>_BASE_IDX` constants, used by AMDGPU register-address helpers to select the correct base segment before adding the offset.
- Address-block comments that identify generated decode regions and their block base addresses, such as `gc_gfx_cpwd_gcutcl2_gcvml2vcdec` at `0xa210` or `gc_gfx_cpwd_cpwd_cprs64dec` at `0x32000`. These comments are not C symbols, but they are important metadata for reviewing generated map boundaries.

Major visible block groups are:

- Continued `gc_gfx_cpwd_cpwd_pfonly_gccacdec`: power throttling, EDC/PCC/PWRBRK/DIDT stall patterns, hysteresis/status/performance counters, GC EDC clock monitoring, CAC soft control, per-block CAC weights, and indirect CAC index/data access.
- `gc_gfx_cpwd_gc_ea_cpwd_gceadec` and `gc_gfx_cpwd_gc_ea_se_gceadec`: EA SDP arbitration, priority, credits, tag/VCC/VCD reserves, request control, misc/status registers, CPWD backdoor credit/data controls, and SDP enable registers.
- `gc_gfx_cpwd_cpwd_gcrdec` and PF-only GCR: GCR PIO/general command controls plus PMM control/status registers.
- `gc_gfx_cpwd_gcutcl2_*`: shared PF/VC and VML2 PF/VC VM controls, including MMIO/DRAM aperture registers, AGP/top-of-memory registers, fault controls/status, VM L2 control, protection fault defaults, fault counters, cache invalidation controls, bank select, L2 context mapping, per-context page-table base/start/end, fault-default addresses, dummy page settings, invalidation requests/acks, performance counters, and translation-bypass/override controls.
- `gc_gfx_cpwd_cpwd_cppdec`: CP front-end, ring buffer, interrupt, VMID/preemption, doorbell, UTCL1, ECC/debug, microcode start, context, HQD graphics queue, DMA watchpoint, timestamp, SDMA command-stream, soft reset, and CPC/CPF/CPG controls.
- `gc_gfx_cpwd_cpwd_cpphqddec`: compute HQD/HPD queue descriptor state, queue base/read/write pointers, doorbell/control/status, EOP/IB/control registers, dequeue requests, and inactive/status reporting.
- `gc_gfx_cpwd_cpwd_gfxdec0`: context and draw-path registers for coherent destination bases, CP pipe/ring/VMID, VGT draw/DMA/tessellation/event state, and GE/VGT controls.
- `gc_gfx_cpwd_cpwd_pfvf_cpdec` and `gc_gfx_cpwd_cpwd_pfvf_grbmdec`: PF/VF-visible CP MEC/ME controls, 64 `regCP_UNMAPPED_QUEUE*` entries, unmapped doorbell/bank registers, and GRBM GFX selector/nowhere registers.
- `gc_gfx_cpwd_cpwd_pfonly_cpdec` and `gc_gfx_cpwd_cpwd_pfonly_cpphqddec`: PF-only fetcher/DFY command/data registers and HPD ROQ/status aliases.
- `gc_gfx_cpwd_cpwd_gfxudec`: user-mode CP and graphics registers, including EOP completion/fence addresses, pipe stats and VGT counters, streamout buffer state, draw/index/event controls, scratch registers, ordered-context identifiers, event write status, VGT primitive/index/instance configuration, tessellation, GS/ES/HS/LS controls, and primitive ID reset.
- `gc_gfx_cpwd_cpwd_cprs64dec`: CP MES and MEC RS64 control state, including program counter and interrupt routine starts, trap/vector/control/status registers, local instruction and scratch apertures, interrupt data registers, data-cache apertures, metadata control, MEC timer compare registers, and the beginning of MEC general-purpose register pairs.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data consumed by AMDGPU/DRM code that token-pastes symbolic register names into offset and base-index macros.

The typical consuming flow is:

1. A GC 12.0.0 source file includes this offset header and the matching mask/shift header.
2. A register-list or accessor macro names a register once and expands both `reg<name>` and `reg<name>_BASE_IDX`.
3. AMDGPU register helpers combine the base segment selected by `_BASE_IDX` with the numeric offset.
4. The resulting MMIO address is read, written, polled, or stored in register tables.

This chunk can change driver behavior only indirectly: wrong constants send later CP, VM, HQD, GCR, GFX, performance, or power-management accesses to the wrong hardware register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants represent static hardware register identity for GC 12.0.0.
- `_BASE_IDX` values are visible as both `0` and `1`; the value is part of address construction and must stay paired with the corresponding offset macro.
- Hardware state affected by consumers includes command processor queue/ring state, VM/L2 translation state, page-table and fault handling state, EDC/CAC/power throttling state, EA SDP credits and arbitration, GCR/PMM controls, PF/VF queue visibility, GFX draw/context state, user-visible counters, and RS64/MES/MEC firmware/control state.
- Several names intentionally alias the same offset, for example `regCP_RB0_BASE` and `regCP_RB_BASE`, `regCP_RINGID` and `regCP_CP_PIPEID`, `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS`, plus phased `regCPG_RCIU_CAM_DATA*` aliases.

## Dependencies

- This header depends on the generated AMD GC register naming convention used by AMDGPU register tables and MMIO helpers.
- Field-level semantics are outside this file; consumers need the sibling GC 12.0.0 mask/shift header, hardware documentation, or generated register database to interpret individual bits safely.
- Absolute MMIO addresses require external base-address tables/macros. This chunk provides offsets and base indices only, not the segment base values.
- CP, MES/MEC, VM, queue, interrupt, performance-counter, and power-management code elsewhere in the AMDGPU driver consumes these symbols through register-list macros or direct register access helpers.
- Neighboring ASIC offset headers for other GC versions are useful for comparison, but this file is the GC 12.0.0-specific contract and should not be mechanically normalized against another version without generator support.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A one-value offset or `_BASE_IDX` drift can compile cleanly while redirecting MMIO to unrelated hardware.
- Every register offset normally has a matching `_BASE_IDX`, but this chunk is not self-contained: line 2491 is the base-index half of a pair started before the chunk, and line 4980 is the offset half of a pair completed after the chunk.
- Token-pasting consumers require exact macro names. Renaming aliases or changing suffix order can break compilation even when numeric offsets are unchanged.
- Duplicate offsets are often intentional compatibility aliases. Deduplication or "cleanup" of apparent repeats would be unsafe.
- Repeated families such as `regCP_UNMAPPED_QUEUE0` through `regCP_UNMAPPED_QUEUE63`, `regGCVM_CONTEXT0` through `regGCVM_CONTEXT15`, performance-counter low/high pairs, and `regCP_MES_DC_APERTURE0` through `regCP_MES_DC_APERTURE15` rely on strict numeric progression.
- The mixed base-index values across adjacent address blocks are significant. Copying a block of macros between base-index domains would compile but target the wrong register aperture.
- Address-block comments are metadata, not enforced by the compiler. If generation loses or misplaces a comment, reviewers may misunderstand block ownership even though C preprocessing still succeeds.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `gc_gfx_cpwd_cpwd_pfonly_gccacdec`, including the offset macro for `regPWRBRK_STALL_PATTERN_3_4` whose `_BASE_IDX` is the first visible line here.
- Next chunk: `regCP_MEC_GP1_HI_BASE_IDX`, the remainder of the `gc_gfx_cpwd_cpwd_cprs64dec` MEC general-purpose register pairs, later CP RS64/MES/MEC definitions, and the eventual close of the generated header.
- External mask/shift definitions are required to know bit layouts, reset values, access widths, write-one-clear behavior, or reserved-bit requirements for any register named here.
- Runtime read/write ordering, locking, polling, and firmware handoff rules are not visible in this offset-only chunk and must be resolved from the AMDGPU consumers.


### chunk_d36b208c0ec0_0003 lines 4981-7473

# Chunk Research: chunk_d36b208c0ec0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 4981-7473

## Scope

This chunk is a middle slice of the generated AMD GC 12.0.0 register-offset header. It contains preprocessor constants only: 2,401 `#define` lines in the requested range, representing 1,201 register-offset macros and 1,200 matching `*_BASE_IDX` macros. There are no functions, structs, enums, executable statements, or include directives in this slice.

The visible macro contract is the same as the rest of the file: each `reg...` symbol maps a hardware register name to a hexadecimal offset, and the adjacent `reg..._BASE_IDX` symbol selects the register base table index used by AMDGPU register access helpers. Most CP/RLC/GC power-domain registers in this chunk use base index `1`; shader-engine registers near the end use base index `0`.

## APIs and Exported Symbols

The API surface is the set of C preprocessor symbols made available by including `gc/gc_12_0_0_offset.h`. Important visible families include:

- `regCP_MEC_*`, `regCP_GFX_RS64_*`, `regCP_CPC_*`, `regCPF_*`, and `regCPG_*`: command processor, MEC, graphics RS64, CPC, CPF, and CPG offsets.
- `regRLC_*`: a large run list controller and power-management group, including SPM counters, SRAM/controller control, firmware interface, save/restore, shadowing, debug, clock, power-gating, and SMU messaging registers.
- `regGCR_*`, `regCHA_*`, `regCHC_*`, `regGC_*`, `regGL2*`, `regGDFLL_*`, `regGRTAVFS_*`, `regRTAVFS_*`, `regXVMIN_*`: graphics cache, channel, GL2, DfLL, voltage/frequency, and related register offsets.
- `regGRBM*`, `regPA_*`, `regSQ*`, `regSPI_*`, `regSX_*`, and `regSPIRA_*`: graphics register bus manager, primitive assembler, shader queue, shader processor interpolator, shader export, and related shader-engine debug/status offsets.
- Address-block comments segment the slice into generated hardware blocks such as `gc_gfx_cpwd_cpwd_chdec`, `gc_gfx_cpwd_cpwd_gl2dec`, `gc_gfx_cpwd_cpwd_perfddec`, `gc_gfx_cpwd_cpwd_perfsdec`, `gc_gfx_cpwd_cpwd_rlcdec`, `gc_gfx_cpwd_cpwd_rlcsdec`, `gc_gfx_se_gfx_se_sqdec`, and `gc_gfx_se_gfx_se_shsdec`.

These symbols are compile-time constants, not callable APIs. Downstream code can use them in register read/write macros, packet builders, firmware setup, debug code, and tables that need GC 12.0.0 MMIO offsets.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is source-order macro declaration:

- The chunk begins in the middle of the CP MEC general-purpose register group with `regCP_MEC_GP1_HI_BASE_IDX` at line 4981.
- It continues through CP MEC local aperture, RS64 interrupt/performance, and DC aperture definitions.
- It transitions into CP graphics RS64, CPWD, GL2, performance, GDFLL/XVMIN/GRTAVFS/RTAVFS, hypervisor, RLC, PSP, power, IMU, GRBM, PA, SQ, SX, and SPI register groups using generated address-block comments as separators.
- It ends in the middle of the SPI load-balancer data group with `regSPI_LB_DATA_PERWGP_WAVE_CS` at line 7473.

The order matters for human audit and generated-header diffing, but C consumers see a flat macro namespace after preprocessing.

## State and Data Model

The state represented here is static hardware address metadata:

- Register offsets are encoded as literal hexadecimal constants, for example CP MEC offsets around `0x2914`, RLC/CPWD offsets around `0x3b000`-`0x3f000`, and shader-engine offsets around `0x1000`-`0x1287`.
- `*_BASE_IDX` macros indicate which base address domain a register belongs to. The visible CPWD/RLC/power/IMU region generally uses `1`; shader-engine GRBM/PA/SQ/SX/SPI region entries use `0`.
- Address-block comments provide generated grouping metadata and base addresses, but they do not participate in preprocessing or runtime behavior.
- Some logical register arrays are represented by repeated numbered macros, including MEC GP registers, DC apertures, CP GFX RS64 GP registers, RLC scratch/restore/shadow/debug registers, GL2A/GL2C perf counters, SQ watch registers, SPI CU masks, SPI waveform lifetime status entries, and SPI active-count/load-balancer registers.

Because this is a generated offset file, the key invariant is that every usable `reg...` macro should have a matching `reg..._BASE_IDX` macro and should agree with the hardware XML/source database used to generate the AMDGPU ASIC register headers.

## Dependencies

This chunk has no direct textual includes or local type dependencies. It depends implicitly on:

- The file-level include guard and license/header emitted outside this chunk.
- AMDGPU register access conventions that consume `(offset, base_idx)` pairs, typically through macros and helpers in driver code.
- Neighbor headers for related metadata: field masks/shifts, defaults, and other GC versions under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/`.
- Source files that include this header, including visible consumers such as `amdgpu/gfx_v12_0.c`, `amdgpu/soc24.c`, `amdgpu/amdgpu_amdkfd_gfx_v12.c`, `amdgpu/sdma_v7_0.c`, `amdgpu/mes_v12_0.c`, `amdgpu/gfxhub_v12_0.c`, and `amdgpu/imu_v12_0.c`.

Downstream code will normally combine these offset constants with mask/shift headers or firmware-facing register tables. This chunk alone does not describe bit layouts or default values.

## Risks and Maintenance Notes

- Generated macro drift is the main risk. A wrong offset or base index can redirect MMIO access to the wrong register block and cause device bring-up, firmware, power-management, debug, or shader-engine failures.
- The chunk boundary splits macro pairs. Line 4981 is the `BASE_IDX` for `regCP_MEC_GP1_HI`, whose offset macro is immediately before this chunk. Line 7473 defines `regSPI_LB_DATA_PERWGP_WAVE_CS`, while its `BASE_IDX` is immediately after this chunk.
- Consumers may rely on exact symbol names matching other generated headers. Renaming or normalizing the macros manually would break compile-time references.
- Address-block comments are useful audit landmarks, but they are not enforced by the compiler. Misplaced generated comments could hide base-domain mistakes during review.
- The repeated numbered groups make off-by-one generation errors plausible. Arrays such as DC apertures, SQ watch registers, SPI CU masks, and SPI lifetime/status registers should be checked against upstream generated data rather than edited by hand.

## Unresolved Cross-Chunk References

- Previous chunk: `regCP_MEC_GP1_HI` at line 4980 is paired with `regCP_MEC_GP1_HI_BASE_IDX` at this chunk's first line.
- Previous chunk: the enclosing address block and earlier CP MEC register groups start before line 4981, so this chunk cannot by itself identify the exact block comment for the opening CP MEC sequence.
- Next chunk: `regSPI_LB_DATA_PERWGP_WAVE_CS_BASE_IDX` at line 7474 completes the macro pair that starts at this chunk's final line.
- Next chunk: additional SPI shader-program and user-data register groups continue after the visible `gc_gfx_se_gfx_se_shsdec` block.
- Whole-file merge should reconcile this chunk with the file-level include guard, the `ix...` indexed-register definitions near the end of the file, and adjacent GC version headers to describe the complete exported register namespace.


### chunk_81cf634bce70_0004 lines 7474-9957

# Chunk Research: chunk_81cf634bce70_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 7474-9957

## Scope

This chunk is a generated AMD GC 12.0.0 register-offset header slice. It defines C preprocessor constants for Graphics Core register offsets and matching `_BASE_IDX` selector constants. The range contains no executable code, structs, enums, inline helpers, masks, shifts, or reset/default values.

The slice starts in the tail of a previous SPI address block at `regSPI_LB_DATA_PERWGP_WAVE_CS_BASE_IDX` and continues through Shader Processor Interpolator status/trap/crawler registers. It then covers complete or mostly complete address blocks for texture decode, render backend decode, RMI, UTCL1, shader stage state, SPI pipe controls, TCP watches, RAS signatures, a large `gfxdec0` context/state register block, PF/VF and PF-only virtualization/control blocks, GL1 controls, SE CAC controls, and the beginning of SE performance counter offsets. The chunk ends at `regSX_PERFCOUNTER0_LO`; the corresponding `regSX_PERFCOUNTER0_LO_BASE_IDX` and later perf-counter registers are outside this requested range.

## APIs And Data Defined

- Public surface is 2,404 `#define reg...` directives in the requested range: 1,202 offset macros and 1,202 `_BASE_IDX` companion macros.
- Offset macros use the pattern `reg<REGISTER_NAME> <hex_offset>`.
- Base-index macros use the pattern `reg<REGISTER_NAME>_BASE_IDX <index>`.
- Visible `_BASE_IDX` values are only `0` and `1`: 270 base-index macros use `0`, mostly the continued SPI/tile/texture/render-backend blocks; 932 use `1`, mostly RMI and later SE/global blocks.
- These macros are intended to be paired with SOC15 register helpers that combine GC IP, instance, base index, and register offset into an MMIO address.
- There are no bitfield encodings here. Field masks and shifts live in the matching `gc_12_0_0_sh_mask.h`; reset/default values live in matching default headers where generated for this ASIC family.

Visible address blocks and offset spans:

- Continued previous SPI block: `regSPI_WF_ACTIVE_COUNT_GFX 0x1288` through `regSPI_CS_CRAWLER_CONFIG 0x1297`, plus the first line's `_BASE_IDX` for `regSPI_LB_DATA_PERWGP_WAVE_CS`.
- `gc_gfx_se_gfx_se_tpdec`, base `0x9400`: TD/TA texture/depth decode control/status/scratch registers from `regTD_CNTL 0x12c5` through `regTA_SCRATCH 0x1304`.
- `gc_gfx_se_gfx_se_rbdec`, base `0x9800`: DB/CB/GB render-backend debug, credits, watermarks, arbitration, backend map, cache, and hardware control registers from `regDB_DEBUG 0x13ac` through `regCB_CACHE_EVICT_POINTS 0x142e`.
- `gc_gfx_se_gfx_se_spipdec2`, base `0x9c80`: `regSPI_PQEV_CTRL 0x14c0` and `regSPI_EXP_THROTTLE_CTRL 0x14c3`.
- `gc_gfx_se_rmi_gfx_se_rmidec`, base `0x2e200`: RMI general control/status, subblock status, XBAR, UTCL1/UTC, formatter, scoreboard, clock, mux, data-credit, redundancy, and CAC registers from `regRMI_GENERAL_CNTL 0x1880` through `regCC_RMI_REDUNDANCY 0x18a2`.
- `gc_gfx_se_gfx_se_utcl1dec`, base `0x9fb0`: UTCL1 control/status offsets from `regUTCL1_CTRL_1 0x158c` through `regUTCL1_STATUS 0x1594`.
- `gc_gfx_se_gfx_se_shdec`, base `0xb000`: 145 shader-stage/SPI/SQ/SX/SQC/GDS constants from shader program checksums, wave limits, LDS, scratch, TBA/TMA, user data, and accumulator state through `regSPI_SHADER_USER_ACCUM_LSHS_3 0x1ad5`.
- `gc_gfx_se_gfx_se_spipdec`, base `0xc700`: SPI arbitration, config, debug, WGP/CU availability, GDS credits, wave counts, event control, and save/restore status from `regSPI_ARB_PRIORITY 0x1f60` through `regSPI_SAVE_RESTORE_STATUS 0x1f75`.
- `gc_gfx_se_gfx_se_tcpdec`, base `0xca80`: TCP watchpoint address/control offsets for watch slots 0-3 from `regTCP_WATCH0_ADDR_H 0x2048` through `regTCP_WATCH3_CNTL 0x2053`.
- `gc_gfx_se_gfx_se_rasdec`, base `0xce00`: RAS signature controls, masks, seeds, and per-unit signatures from `regRAS_SIGNATURE_CONTROL 0x2120` through `regRAS_GE_SIGNATURE1 0x214d`.
- `gc_gfx_se_gfx_se_gfxdec0`, base `0x28000`: 531 graphics context/render-state offsets from `regDB_RENDER_CONTROL 0x0000` through `regCB_MEM7_INFO 0x03c7`.
- `gc_gfx_se_gfx_se_pfvf_padec`, base `0x2a500`: PF/VF PA/SC VRS, centroid, conservative rasterization, shader control, AA, raster, binner, and memory-scope offsets from `regPA_SC_VRS_SURFACE_CNTL 0x0940` through `regSC_MEM_SCOPE 0x0965`.
- `gc_gfx_se_gfx_se_pfvf_sqdec`, base `0x2a780`: PF/VF SQ runtime, trap, scratch, TBA/TMA, and VMID state from `regSQ_RUNTIME_CONFIG 0x09e0` through `regSQ_SHADER_TMA_HI 0x09e9`.
- `gc_gfx_se_gfx_se_pfonly_spidec`, base `0x2e500`: PF-only SPI debug/context-save controls from `regSPI_CDBG_SYS_GFX 0x1940` through `regSPI_COMPUTE_WF_CTX_SAVE_STATUS 0x194e`.
- `gc_gfx_se_gfx_se_pfonly_utcl1dec`, base `0x2e600`: PF-only UTCL1 control, perf, and identity-mode offsets from `regUTCL1_CTRL_0 0x1980` through `regUTCL1_IDENTITY_MODE7 0x198e`.
- `gc_gfx_se_gfx_se_pfonly_tcpdec`, base `0x2e680`: PF-only TCP invalidate, status/control, stale, debug, and arbitration offsets from `regTCP_INVALIDATE 0x19a0` through `regTCP_ARB 0x19a8`.
- `gc_gfx_se_gfx_se_pfonly2_spidec`, base `0x2f000`: SPI per-CU resource reserve and enable offsets for CUs 0-15 from `regSPI_RESOURCE_RESERVE_CU_0 0x1c00` through `regSPI_RESOURCE_RESERVE_EN_CU_15 0x1c1f`.
- `gc_gfx_se_gfx_se_gfxudec`, base `0x30000`: VGT/PA/SPI user-mode or late graphics state offsets, including TF rings, GS instance count, primitive filtering, NGG controls, small-primitive filter controls, and SPI launch controls from `regVGT_TF_RING_SIZE 0x224e` through `regSPI_GRP_LAUNCH_GUARANTEE_CTRL 0x244b`.
- `gc_gfx_se_gfx_se_gl1dec`, base `0x33400`: GL1, GL1A, GL1C, GL1I, GL1X, GL1XA, GL1XC, and GL1XI cache/control offsets from `regGL1_ARB_CTRL 0x2d00` through `regGL1XC_CTRL2 0x2d4d`.
- `gc_gfx_se_gfx_se_pfonly_secacdec`, base `0x33a00`: SE CAC PF-only controls, weights, override, EDC counter, clock counter, and indirect access offsets from `regSE_CAC_CTRL_1 0x2e80` through `regSE_CAC_IND_DATA 0x2f7f`.
- `gc_gfx_se_gfx_se_perfddec`, base `0x34000`: initial performance counter offsets for GE2, GRBMH, PA_SU, PA_SC, SPI, PC, SQ, SQG, and the first SX low counter from `regGE2_SE_PERFCOUNTER0_LO 0x30b4` through `regSX_PERFCOUNTER0_LO 0x3240`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time data consumed by macro expansion.

The normal consuming flow is:

1. A GC 12.0.0 implementation includes `gc/gc_12_0_0_offset.h` with the matching GC 12.0.0 mask/default headers.
2. Driver code names a `reg...` macro in a SOC15 helper such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15`, or related RLC/XCC accessors.
3. The helper uses the register's offset plus the generated `_BASE_IDX` and IP instance selection to compute the hardware address.
4. If fields are needed, the caller combines the offset macro with masks/shifts from `gc_12_0_0_sh_mask.h`.

Concrete visible consumers in this repository include `gfx_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, `soc24.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, and `imu_v12_0.c`, all of which include `gc/gc_12_0_0_offset.h`. Within this chunk, the TCP watchpoint offsets are directly used by `amdgpu_amdkfd_gfx_v12.c` to compute `TCP_WATCH_STRIDE` and program watchpoint registers relative to `regTCP_WATCH0_ADDR_H`.

## State And Data Effects

- The chunk itself creates no mutable state and performs no reads or writes.
- It defines compile-time constants that identify hardware register locations.
- Runtime state affected by consumers includes shader program/checksum and user-data state, SPI arbitration and save/restore status, TCP watchpoints, RAS signature collection, depth/color/render-backend setup, viewport/scissor/clip/VRS/AA/rasterization state, color target metadata, PF/VF trap and identity controls, per-CU SPI resource reservation, GL1 cache controls, SE CAC telemetry/weights, and hardware performance counters.
- The `_BASE_IDX` values are part of the address contract. A register offset with the wrong base index can still compile but address a wrong block or instance.
- Several offset sequences encode array-like hardware state: 16 viewports/scissors, 6 user clip planes with X/Y/Z/W components, 8 color targets, 8 memory info registers, 16 SPI resource reservation entries, and multiple low/high performance counters. Consumers often rely on these arithmetic patterns.

## Dependencies

- Matching field header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`.
- Matching generated default/value headers for GC 12.0.0 where available; this offset header alone does not define reset values.
- SOC15/IP base-address machinery in AMDGPU register access helpers, including `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_RLC`, `WREG32_FIELD15`, and XCC-aware variants.
- AMDGPU GC 12 users that include this header: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, `soc24.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, and `imu_v12_0.c`.
- Neighbor generated offset headers such as `gc_12_1_0_offset.h`, `gc_11_5_0_offset.h`, and `gc_11_0_0_offset.h` contain similar register names and are useful for comparison, but must not be mixed into GC 12.0.0 programming.
- The authoritative register database or generator that produced block ordering, base addresses, and omissions is outside this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-digit change to an offset or base index can silently redirect MMIO accesses while preserving C compilation.
- Macro names are ABI-like within the driver source. Token-pasting, direct references, and version-specific include sets depend on exact `reg` prefixes, suffixes, instance numbers, and `_BASE_IDX` names.
- Offset/mask/default headers must stay synchronized by ASIC generation. Pairing a GC 12.0.0 offset from this chunk with a GC 12.1 or GC 11 mask can produce plausible but wrong register programming.
- Partial chunk boundaries are risky for automated summaries: line 7474 is only a `_BASE_IDX` companion for a prior offset, and line 9957 is only the offset half of `regSX_PERFCOUNTER0_LO`.
- Aliased offsets are intentional in this generated style. For example, `regGB_ADDR_CONFIG` and `regGB_ADDR_CONFIG_1` both map to `0x13de`; these should not be deduplicated without checking the hardware contract.
- Array-like register families must preserve stride and ordering. TCP watchpoint code computes stride from adjacent watch registers; viewport, color target, CU reserve, and perf-counter loops may rely on comparable generated regularity.
- PF/VF, PF-only, and user/context blocks have different access semantics even when register names are similar. Moving a macro between blocks or changing `_BASE_IDX` can break virtualization isolation or privileged programming paths.
- Manual edits are high risk because this is generated hardware data. Regeneration from the source register database is safer unless a patch documents a specific hardware correction.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of the SPI block and the offset for `regSPI_LB_DATA_PERWGP_WAVE_CS`, whose `_BASE_IDX` appears as the first line here.
- The next chunk contains `regSX_PERFCOUNTER0_LO_BASE_IDX`, remaining SX/TA/TD/TCP/DB/CB/GL1/SQ/SQC performance counters, and any later blocks after the requested range.
- Field-level meaning for every register requires `gc_12_0_0_sh_mask.h`, outside this chunk.
- Runtime semantics of programming these offsets require AMDGPU consumer code in GFX, KFD, MES, SDMA, GFXHUB, IMU, reset, virtualization, RAS, and performance-counter paths.
- The register generator/database that explains base-address numbering, duplicate aliases, reserved gaps, and generated block partitioning is not visible in this chunk.


### chunk_13ca5715c310_0005 lines 9958-11061

# Chunk Research: chunk_13ca5715c310_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 9958-11061

## Scope

This chunk is the tail of the generated GC 12.0.0 register-offset header. It contains preprocessor constants only: no functions, structs, enums, executable code, or runtime branch logic are defined in the range.

The slice defines 1,049 `#define` entries: 719 `reg...` MMIO-style register offset names, 330 `ix...` indexed-register names, and 360 companion `_BASE_IDX` macros. It starts mid-family at `regSX_PERFCOUNTER0_LO_BASE_IDX`, because `regSX_PERFCOUNTER0_LO` is on the previous line, and it ends with the final `ixSE_CAC_*` definitions plus the file-closing `#endif`.

## APIs And Data Defined

The public API surface is a set of C macros consumed by AMDGPU register access code and generated register tables:

- Performance counter data registers for shader/texture/cache/render blocks: `regSX_PERFCOUNTER*_LO/HI`, `regTA_PERFCOUNTER*`, `regTD_PERFCOUNTER*`, `regTCP_PERFCOUNTER*`, `regGL1C_PERFCOUNTER*`, `regGL1XC_PERFCOUNTER*`, `regCB_PERFCOUNTER*`, `regDB_PERFCOUNTER*`, `regRMI_PERFCOUNTER*`, `regPA_PH_PERFCOUNTER*`, `regUTCL1_PERFCOUNTER*`, `regGL1A_PERFCOUNTER*`, and `regGL1XA_PERFCOUNTER*`.
- Performance counter selection/control registers in address block `gc_gfx_se_gfx_se_perfsdec` at base `0x36000`, including `regGE2_SE_PERFCOUNTER*_SELECT`, `regGRBMH_PERFCOUNTER*_SELECT`, `regPA_SU_*`, `regPA_SC_*`, `regSPI_*`, `regPC_*`, `regSQ_*`, `regSQG_*`, `regSX_*`, `regTA_*`, `regTD_*`, `regTCP_*`, `regGL1C/GL1XC_*`, `regCB_*`, `regDB_*`, `regRMI_*`, `regPA_PH_*`, `regUTCL1_*`, `regGL1A_*`, and `regGL1XA_*`.
- SQ thread-trace register offsets: `regSQ_THREAD_TRACE_BUF*_SIZE`, `BASE_LO`, `BASE_HI`, `CTRL`, `MASK`, `TOKEN_MASK`, `WPTR`, `HALT`, restore/status counters, draw/marker counters, dropped counter, and finish debug.
- Power/clock-gating controls in `gc_gfx_se_gfx_se_pwrdec`, `gc_gfx_se_gfx_sc_pwrdec`, and `gc_gfx_se_gfx_se_gl1_pwrdec`, including `regGFX_ICG_*`, `regCGTT_*`, `regICG_*`, `regSQ_*_CLK_CTRL`, `regDB_CGTT_CLK_CTRL_0`, and GL1/GL1X MGCG override controls.
- Hardware configuration/remap/security registers in `gc_gfx_se_gfx_se_hypdec`, `gc_gfx_se_gfx_se_grbmh_hypdec`, `gc_gfx_se_gfx_se_grbm_hypdec`, and `gc_gfx_se_gfx_se_utcl1_pspdec`: `regGL1_PIPE_STEER`, `regGC_USER_SHADER_ARRAY_CONFIG`, shader array/unit-disable aliases, RB/RMI redundancy, shader-rate config aliases, WGP/RB/GRBM shader-array remap controls, and `regUTCL1_SECURITY`.
- Indexed CAC registers in `cpwd_gccacind`: `ixGC_CAC_ID`, `ixGC_CAC_CNTL`, accumulator slots for CP/EA/UTCL2/GE/PMM/SDMA/CHC/RLC/GRBM/GL2C, LUT/status registers, and fixed-pattern perf counters.
- Indexed RTAVFS generic registers `ixRTAVFS_REG0` through `ixRTAVFS_REG194` in `rtavfs_rtavfs_ind_reg_blk`.
- Debug/SQ indexed registers: `ixPACKER_CONTROL` in `dbgu_gfx_ports_blk`, SQ wave debug/status/allocation/trap/scratch/HW ID/scheduler/cycle/PC/TTMP/M0/EXEC registers in `gfx_se_sqind`, and `ixSE_CAC_ID` plus `ixSE_CAC_CNTL` in `gfx_se_secacind`.

All visible `reg..._BASE_IDX` constants in this range have value `1`. The visible `ix...` indexed-register constants do not have companion `_BASE_IDX` macros in this slice.

## Control Flow

There is no executable control flow in this chunk. The macros participate in control flow indirectly when driver code selects a register symbol, computes an offset with AMDGPU register access helpers, and performs MMIO or indexed-register reads/writes.

Typical consumer flow is:

1. A GC 12.0.0 implementation includes this generated offset header and related mask/default headers.
2. Code refers to an address macro such as `regSQ_THREAD_TRACE_CTRL` or indexed macro such as `ixSQ_WAVE_STATUS`.
3. Register helper macros/functions combine the offset and base index, or route an `ix...` index through the appropriate indirect access path.
4. Hardware state is read, written, or captured for debug/performance tooling.

The chunk itself does not enforce ordering between performance-counter select registers and counter data registers. Consumers must know when to program selector/control registers, when to sample counters, and how to pair `*_LO` and `*_HI` reads.

## State And Data Effects

The file has no mutable local state. Its constants describe hardware-visible state:

- `*_PERFCOUNTER*_LO/HI` macros identify counter data registers whose contents change as the GPU runs.
- `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_CTRL`, `*_FILTER`, and related macros identify configuration registers that choose events, filtering, sampling behavior, or counter enablement.
- SQ thread-trace macros identify trace buffer base/size, write pointer, halt, status, and accounting registers.
- Clock-gating and power-control macros identify state that can affect functional blocks such as SPI, PC, VGT, PA, SQ/SQG, SX, TA/TD/TCP, CB, DB, RMI, GL1/GL1X, UTCL1, GRBMH, and SE CAC.
- Harvesting/remap/configuration macros identify shader-array, WGP, RB, RMI, GL1 pipe steering, and security state.
- `ixSQ_WAVE_*` and related indexed registers expose per-wave execution/debug state, including active/idle state, mode/status, allocations, instruction-buffer state, exception flags, trap control, scratch base, hardware IDs, shader cycles, PC, TTMP registers, M0, and EXEC.

Incorrect constants here do not corrupt CPU memory directly, but they can cause consumers to touch the wrong GPU register, misconfigure power/performance/debug state, or read misleading diagnostic data.

## Dependencies

- This header depends on C preprocessor inclusion. It provides macro names and literal offsets only; it has no include statements in this slice.
- `reg...` constants pair with `_BASE_IDX` constants used by AMDGPU register accessor macros to select the correct register aperture/base. In this chunk every visible base index is `1`.
- `ix...` constants depend on indirect-address accessors for their address block, for example CAC, RTAVFS, DBGU, SQ indexed wave state, or SE CAC access paths.
- Field interpretation is outside this file. Consumers need the matching GC 12.0.0 `*_sh_mask.h` and default headers to pack/unpack fields and understand reset values.
- A repository search shows direct use of at least `ixSQ_WAVE_STATUS` by GC implementation code such as `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, through `wave_read_ind(...)`. Many other macros in this chunk may be referenced indirectly through generated tables or token-pasting helpers rather than direct literal references.
- Similar symbol families exist in adjacent GC versions (`gc_11_*`, `gc_12_1_0`, and older GC offset headers), but these values are ASIC-specific and should not be assumed interchangeable.

## Risks And Invariants

- Numeric fidelity is the main invariant. These are hardware contract constants; a one-value drift can silently read or write an unrelated register.
- Macro spelling is part of the API. Register helpers, generated tables, and token-pasting patterns can depend on exact names such as `_BASE_IDX`, `_SELECT1`, `_LO`, and `_HI`.
- Paired low/high counter and address registers must remain paired. Consumers reading 64-bit counters or programming 64-bit trace addresses depend on exact `*_LO`/`*_HI` adjacency and naming.
- Repeated instance families must preserve numbering and gaps. This chunk includes regular series such as SQ/SQG counters, RTAVFS `REG0`-`REG194`, TTMP `0`-`15`, and multiple per-block perf counter selectors, but it also includes intentional holes and aliases.
- Some different macro names intentionally share the same offset, for example `regGRBMH_CP_PERFMON_CNTL` and `regCP_PERFMON_CNTL_1` at `0x3808`, `regGRBMH_GC_USER_SA_UNIT_DISABLE` and `regGC_USER_SA_UNIT_DISABLE_1` at `0x5b92`, and `regGC_USER_SHADER_RATE_CONFIG` and `regGC_USER_SHADER_RATE_CONFIG_1` at `0x5b97`. Deduplication by value would lose semantic names.
- Chunk-local validation is limited because the range starts mid-register group and spans multiple generated address blocks. Completeness checks must account for lines outside this chunk.
- Manual edits are risky because this file appears generated from AMD ASIC register data. Local changes can diverge from matching mask/default headers and from other GC-generation register maps.

## Unresolved Cross-Chunk References

- The line immediately before this range defines `regSX_PERFCOUNTER0_LO`; this chunk begins with only its `_BASE_IDX` companion.
- Earlier chunks contain the beginning of the performance-counter data-register region, including SQ/SQG counters and the address-block context before `regSX_PERFCOUNTER0_LO`.
- Field masks and shifts for every register named here are outside this file, in the matching GC 12.0.0 mask header.
- Default/reset values for these registers are outside this file, in the matching GC 12.0.0 default header.
- Consumer-specific sequencing for performance counters, SQ thread trace, power gating, harvesting/remap, security, RTAVFS, and SQ wave debug access is outside this chunk.
- The file-level include guard opens before this range; only the closing `#endif` is visible at the end of the chunk.

