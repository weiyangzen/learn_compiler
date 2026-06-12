# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_99c66eb8a16a_0001: lines 1-2941
- chunk_293a678f4d90_0002: lines 2942-3866

## Synthesized Findings

### chunk_99c66eb8a16a_0001 lines 1-2941

# Chunk Research: chunk_99c66eb8a16a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`
Line range: 1-2941

## Scope

This chunk is the first 2,941 lines of the generated AMD GC 9.0 register-default header. It starts with the AMD MIT-style license, opens the `_gc_9_0_DEFAULT_HEADER` include guard, and defines default reset/programming values for many Graphics Core register blocks.

The range is data-only C preprocessor content. It contains no functions, structs, enums, variables, inline helpers, or executable statements. The public surface is a large set of `#define` constants named mostly `mm<REGISTER>_DEFAULT`, with one include-guard macro. In this range there are 2,827 `#define` lines; 2,826 are `mm*` register-default constants and 376 register defaults are non-zero.

## APIs And Data Defined

The macro API maps GC 9.0 register names to 32-bit default values. Consumers include the matching offset and shift/mask headers to turn the same symbolic register names into MMIO accesses, then use these defaults as initial values or restoration values before setting selected fields.

Visible address blocks and ranges:

- Lines 25-69, `gc_grbmdec`: GRBM control/status, reset, traps, scratch, RSMU, IH credit, UTCL2 invalidation range, and error defaults.
- Lines 70-144, `gc_cpdec`: CP/CPC/CPF status, stalls, free counts, ME/MEC controls, ring read pointers, queue thresholds, ROQ/STQ/MEQ state, and interrupt debug defaults.
- Lines 145-207, `gc_padec`: VGT/WD/IA/PA setup defaults for primitive assembly, DMA FIFOs, cache invalidation, shader-array config, UTCL1 controls, binning event controls, and scan-converter controls.
- Lines 208-346, `gc_sqdec`: SQ/SQC/LDS/shader memory defaults, interrupt mask/message controls, UTCL1 controls, shader trap base/memory addresses, SQC EDC, VM controls, and SPI/SX/TMP wave-related setup.
- Lines 347-429, `gc_shsdec`: shader/SPI/SX per-shader-stage controls, LDS/SQ watch/debug defaults, wave-limit registers, and trap-screen bounds.
- Lines 430-442, `gc_tpdec`: texture block defaults for TD, TA, TCP config, and scratch.
- Lines 443-458, `gc_gdsdec`: GDS/GWS/OA/append/consume and GDS CSB defaults.
- Lines 459-546, `gc_rbdec`: DB/CB/RB backend, compression, DCC, debug, Coher, SX/CB/DB controls, and backend-disable defaults.
- Lines 547-577, `gc_rmi_rmidec`: RMI controls, queues, cache counter, credits, debug, and spare defaults.
- Lines 578-591, `gc_utcl2_atcl2dec`: ATC L2 control, fault-status, debug, perf control, address-translation, and clock-gating defaults.
- Lines 592-622, `gc_utcl2_vml2pfdec`: VM L2 controls, protection-fault status/default address, fault counters, context invalidation response, and clock-gating defaults.
- Lines 623-828, `gc_utcl2_vml2vcdec`: VM context 0-15 controls, page-table bases/starts/ends, invalidate requests, PASID mappings, and invalidation acknowledgement defaults.
- Lines 829-861, `gc_utcl2_vmsharedpfdec` and `gc_utcl2_vmsharedvcdec`: VM aperture, AGP/FB locations, local HBM lock, and L1 TLB defaults.
- Lines 862-905, `gc_tcdec`: TCP/TCC/TCA/TCI invalidation, EDC, debug, and TCC control defaults.
- Lines 906-1154, `gc_shdec`: shader program resources, user data, scratch, dispatch, compute queue/thread-trace, persistent-state, and compute debug defaults.
- Lines 1155-1468, `gc_cppdec`, `gc_cppdec2`, and `gc_cpphqddec`: CP queue, MQD/HQD, IB, doorbell, EOP, semaphore, VMID, interrupt, dequeue, and context-save defaults.
- Lines 1469-1499, `gc_didtdec` and `gc_gccacdec`: DIDT indirect access and graphics CAC/temperature/current accumulator defaults.
- Lines 1500-1644, `gc_tcpdec`, `gc_gdspdec`, and `gc_rasdec`: TCP watch/perf controls, GDS VMID/GWS/OA state, GDS perf and context-switch counters, and RAS signature defaults.
- Lines 1676-2579, `gc_gfxdec0` and `gc_gfxudec`: the largest visible register groups, covering DB/CB color/depth state, PA/VGT/SPI/SX shader and raster state, CP EOP/dma/debug controls, and user-facing graphics pipeline defaults.
- Lines 2580-2787, `gc_perfddec`, `gc_utcl2_atcl2pfcntrdec`, and `gc_utcl2_vml2prdec`: low/high perf-counter value defaults for CP, GRBM, WD/IA/VGT/PA/SPI/SQ/SX/GDS/TA/TD/TCP/TCC/TCA/CB/DB/RLC/RMI and UTCL2 counters.
- Lines 2788-2941, start of `gc_perfsdec`: perf-counter selector and control defaults for CP, GRBM, WD/IA/VGT/PA/SPI/SQ/SX/GDS/TA/TD/TCP/TCC/TCA/CB/DB and the beginning of RLC SPM perfmon setup.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard opened at line 20; its closing `#endif` is outside this range.

At runtime these constants influence driver control flow indirectly:

1. A GC 9.0 consumer includes `gc_9_0_default.h` together with `gc_9_0_offset.h` and `gc_9_0_sh_mask.h`.
2. The consumer reads or seeds a 32-bit register value, often with an `mm*_DEFAULT` macro.
3. It updates named fields via `REG_SET_FIELD`/`WREG32_FIELD15` or writes the value through `WREG32_SOC15`, `WREG32_SOC15_RLC`, `amdgpu_ring_emit_wreg`, or related AMDGPU MMIO/ring helpers.
4. The hardware interprets the resulting register value as queue, VM, cache, shader, raster, RAS, or perf-monitor state.

Visible examples outside this header include `gfxhub_v1_0.c`, where `mmVM_L2_CNTL3_DEFAULT` and `mmVM_L2_CNTL4_DEFAULT` seed VM L2 cache programming before selected fields are overwritten, and `gfx_v9_0.c`, where `mmSPI_WCL_PIPE_PERCENT_CS0_DEFAULT` and `mmSPI_WCL_PIPE_PERCENT_GFX_DEFAULT` restore wave-limit registers when QoS limiting is disabled.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data representing GC 9.0 register reset/default values.

State affected by consumers includes:

- GRBM global graphics control, reset, trap, clock, scratch, and error state.
- Command processor, MEC/CPC/CPF, HQD/MQD, ring, doorbell, IB, EOP, VMID, and queue scheduling state.
- GFX pipeline defaults for VGT/PA/SPI/SQ/SX/DB/CB/RB/TC/GDS and compute dispatch registers.
- VM/GFXHUB translation state, including VM context page-table defaults, invalidation, fault reporting, system aperture, FB/AGP locations, and L1/L2 TLB/cache controls.
- Shader memory, scratch, trap, user-data, wave-limit, and thread-trace defaults.
- RAS signature controls and EDC-related defaults for selected cache/texture blocks.
- Performance counter, selector, window, sample-delay, and RLC SPM defaults.

Many defaults are zero, indicating reset/inactive state for status, counters, addresses, queue pointers, debug controls, and perf counters. Non-zero defaults encode hardware reset policy or driver baseline values such as queue thresholds, FIFO depths, interrupt masks, VM/cache controls, binning controls, perf-counter selector masks, and wave-limit restore values.

## Dependencies

- Direct include users visible in this repository are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- `vega10_inc.h` aggregates this header with `gc_9_0_offset.h` and `gc_9_0_sh_mask.h`, plus other Vega10 THM/MP/NBIO generated register headers.
- Correct use depends on the matching GC 9.0 offset header for `mm<REGISTER>` offsets and the matching shift/mask header for fields such as `VM_L2_CNTL3`, `VM_L2_CNTL4`, and SPI wave-limit registers.
- Register access depends on AMDGPU SOC15 helper macros and functions such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_RLC`, `WREG32_FIELD15`, `REG_SET_FIELD`, and ring write helpers.
- The authoritative semantics for each bit field are not in this default header; they are split across generated shift/mask headers, hardware documentation, and consuming driver code.

## Risks And Invariants

- The primary invariant is exact register-map fidelity. A wrong default can silently program hardware into a bad baseline, causing VM faults, queue failures, hangs, rendering corruption, broken QoS restore, or misleading performance/RAS state.
- Macro names are part of the API. Consumers refer to exact generated names, often through register/field helper macros, so renaming or changing prefixes/suffixes is a build-breaking change even if values are unchanged.
- Default values are generation-specific. GC 9.0 defaults must not be mixed with adjacent GC generations or with offset/shift headers from a different ASIC version.
- Zero defaults are meaningful. Bulk cleanup that removes apparently redundant zero definitions would break token-pasting consumers and compile-time references.
- Non-zero defaults often encode masks or reset-safe selector values rather than obvious booleans. Examples in this chunk include CP queue thresholds, VM L2 controls, SPI/SQ/TCP/TCC/TCA perf selector defaults, and `mmSQ_PERFCOUNTER_MASK_DEFAULT`.
- Several blocks contain repeated instance/context families, especially VM contexts 0-15, CP queues/HQDs, shader stages, perf counters, and color/depth targets. Copy/paste or generation errors may compile cleanly while targeting the wrong hardware instance.
- Some defaults are used as seeds before field modification. A change to an unrelated preserved bit in a default can affect a later register write even when the consuming code only appears to set one or two fields.
- The chunk is not a standalone complete header because the include guard and `gc_perfsdec` block continue past line 2941.

## Unresolved Cross-Chunk References

- `gc_perfsdec` continues after line 2941 with the rest of the RLC SPM sample-delay, mux/select, RLC perf counter, and later performance-control defaults. Analysis of performance selector coverage is incomplete without the next chunk.
- The closing include guard and later address blocks are outside this range, including `gc_utcl2_atcl2pfcntldec`, `gc_utcl2_vml2pldec`, `gc_rlcpdec`, `gc_pwrdec`, `gc_ea_pwrdec`, `gc_utcl2_vmsharedhvdec`, `gc_hypdec`, and indirect blocks such as `gccacind`, `secacind`, `sqind`, and `didtind`.
- Field-level interpretation requires `gc_9_0_sh_mask.h`; this chunk only gives whole-register defaults.
- Absolute MMIO addresses require `gc_9_0_offset.h` and SOC15 base-address data; this chunk does not define register offsets.
- The generated source database/tool that produced these defaults is not present in this chunk, so hardware reasons for specific reset values, gaps, aliases, and repeated instance patterns remain external.


### chunk_293a678f4d90_0002 lines 2942-3866

# Chunk Research: chunk_293a678f4d90_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`
Line range: 2942-3866

## Scope

This chunk is the closing slice of the generated GFX9 graphics-core register-default header. It contains only preprocessor constants for reset/default values of GC 9.0 registers and then closes the `_gc_9_0_DEFAULT_HEADER` include guard at line 3866.

The range starts in the tail of the previous `gc_perfsdec` address block with RLC SPM/performance-monitor defaults, then covers complete visible blocks for `gc_utcl2_atcl2pfcntldec`, `gc_utcl2_vml2pldec`, `gc_rlcpdec`, `gc_pwrdec`, `gc_ea_pwrdec`, `gc_utcl2_vmsharedhvdec`, `gc_hypdec`, `gccacind`, `secacind`, `sqind`, and `didtind`. It defines 888 register-default macros: 480 direct MMIO-style `mm..._DEFAULT` macros and 408 indexed-register `ix..._DEFAULT` macros.

There are no functions, structs, enums, inline helpers, declarations, or executable statements in this chunk.

## APIs And Data Defined

- The API surface is a set of C preprocessor constants named `mm<REGISTER>_DEFAULT` and `ix<REGISTER>_DEFAULT`.
- `mm..._DEFAULT` values represent direct GC register reset/default values. Visible families include RLC performance counters, ATC L2 and MC VM L2 counters, RLC control/status/power-gating state, CGTS/CGTT power and clock-throttle controls, VM/IOMMU/ATS registers, hypervisor/IOV command-processor and RLC registers, and SDMA busy/status defaults.
- `ix..._DEFAULT` values represent indirect/indexed register defaults. Visible indexed families include GC CAC weights/accumulators/overrides, SE CAC controls, SQ wave debug state, and DIDT dynamic throttling controls.
- Most performance, status, scratch, counter, address, data, command, interrupt, and accumulator defaults are `0x00000000`.
- Nonzero defaults encode hardware reset policy and are the important values in this range. Examples include `mmRLC_PERFMON_CLK_CNTL_DEFAULT 0x00000001`, `mmRMI_PERF_COUNTER_CNTL_DEFAULT 0x00080240`, `mmRLC_CNTL_DEFAULT 0x00000001`, `mmRLC_MEM_SLP_CNTL_DEFAULT 0x00020200`, `mmRLC_LB_CNTR_MAX_DEFAULT 0xffffffff`, `mmRLC_CGTT_MGCG_OVERRIDE_DEFAULT 0xffffffff`, `mmRLC_CP_SCHEDULERS_DEFAULT 0x58504840`, `mmCGTS_SM_CTRL_REG_DEFAULT 0x00600200`, `mmSQ_POWER_THROTTLE_DEFAULT 0x3fff3fff`, `mmVM_IOMMU_MMIO_CNTRL_1_DEFAULT 0x00000100`, `mmGRBM_GFX_INDEX_SR_DATA_DEFAULT 0xe0000000`, `mmRLC_GPU_IOV_VF_DOORBELL_STATUS_DEFAULT 0x0000ffff`, `ixGC_CAC_CNTL_DEFAULT 0x000001fe`, and the repeated DIDT control defaults such as `0x0000ff00`, `0x00ff00ff`, `0x18800004`, and `0x00fff000`.
- Repeated register families are intentional. For example, `mmCGTS_CU0_*` through `mmCGTS_CU15_*` establish per-compute-unit power defaults, and `ixDIDT_{SQ,DB,TD,TCP,DBR}_*` repeat the same throttling/EDC pattern across graphics sub-blocks.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control structure is the include guard that was opened near the top of the file and is closed by the final `#endif`.

The typical consuming flow is:

1. GFX9 code includes `gc_9_0_default.h` along with matching offset and shift/mask headers.
2. Driver code or generated tables refer to symbolic `*_DEFAULT` macros when comparing, initializing, restoring, or documenting hardware register state.
3. Register access helpers use separate offset macros to read or write MMIO/indirect registers; this header contributes the value to write or expect, not the address.

Any behavioral effect is indirect. A wrong value here can alter initialization, clock/power gating, virtualization/IOV setup, RLC firmware coordination, performance monitoring, CAC accounting, SQ debug state, or DIDT throttling when a consumer writes the macro value into hardware.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware reset/default state for GFX9 GC blocks.
- RLC-related defaults cover safe mode, SMU/RLCV command paths, timers, load balancing, GPU clock capture, GPM threads, power gating, UTCL1 controls, SRM/CSIB state, semaphores, scratch/general registers, and RLC/SMU messages.
- Power/clock defaults cover CGTS compute-unit clock controls, CGTT per-block clock controls, SQ power throttle registers, and EA/UTCL2 clock gating controls.
- VM/hypervisor defaults cover VF framebuffer offsets, MARC base/relocation/length ranges, IOMMU and PCIe ATS controls, command-processor microcode access aliases, GRBM save/restore data, RLC GPU IOV scheduling/status/doorbell fields, and SDMA busy/status fields.
- CAC defaults define coefficient/weight registers, zeroed accumulators, and disabled override values across GC blocks such as BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, SPI, SQ, SX, TA, TCC, TCP, TD, VGT, WD, CU, EA, RMI, UTCL2 ATCL2/router/VML2/walker, and SE.
- SQ indexed defaults expose zeroed wave debug/register state: mode, status, trap status, HW ID, allocations, PC, instruction words, IB debug/status, temporary registers, `M0`, `EXEC`, and interrupt-word fields.
- DIDT defaults encode repeated stall, tuning, auto-release, EDC, delay, overflow, rolling-power-delta, and stall-event-counter state for SQ, DB, TD, TCP, and DBR.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- Address information is not in this file. Consumers need the matching GFX9 offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`, to know where these default values apply.
- Field-level semantics come from the matching shift/mask header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`.
- Indirect `ix...` defaults depend on index/data access paths for the GC indexed register spaces, not direct MMIO offsets in this header.
- The values appear generated from AMD ASIC register specifications. The generator/source database is not present in this chunk, so the numeric constants should be treated as an external hardware contract rather than locally derived logic.

## Risks And Invariants

- Exact macro spelling is an ABI-like contract for in-tree token-pasting and direct references. Renaming `mm..._DEFAULT` or `ix..._DEFAULT` macros can break compilation even when the value is unchanged.
- Exact numeric fidelity matters. A single changed bit can enable or disable clock gating, power gating, virtualization behavior, performance counters, throttling, or debug state in hardware.
- Repeated families are not necessarily uniform. For example, some `mmCGTS_CU*_TA_SQC_CTRL_REG_DEFAULT` values differ between CUs, and `mmCGTS_CU1_TCPI_CTRL_REG_DEFAULT` differs from most other TCPI defaults. Bulk normalization would be risky.
- All-ones defaults such as `0xffffffff` in RLC power-gating/status masks and all-zero defaults in command/status registers have different meanings; zero should not be assumed to mean "unused."
- Indexed `ix...` constants and direct `mm...` constants share the same suffix convention but are accessed through different register paths. Mixing them in restore/init tables would target the wrong access mechanism.
- The chunk begins after the `gc_perfsdec` block header and ends with the file-level `#endif`; it is not independently meaningful as a standalone header.
- Because this is a generated header, formatting and grouping help preserve auditability against upstream or generated output. Manual edits outside regeneration can create hard-to-detect hardware regressions.

## Unresolved Cross-Chunk References

- The `gc_perfsdec` address-block header and earlier RLC SPM performance defaults are before line 2942, so this chunk only sees the tail of that block.
- The include guard opening, license, and earlier GC 9.0 default blocks are outside this range.
- The matching GFX9 offset and shift/mask headers are required to resolve addresses and bitfields for every macro in this chunk.
- Consumers in `gfx_v9_0.c`, `gfxhub_v1_0.c`, and Vega10 powerplay code determine which of these defaults are actually written, compared, or overridden at runtime.
- Hardware-specific explanations for nonuniform per-CU defaults, CAC weights, RLC scheduler encodings, and DIDT stall patterns are not visible in this generated default header.

