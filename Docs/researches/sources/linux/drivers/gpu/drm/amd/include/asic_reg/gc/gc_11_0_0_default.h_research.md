# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_45ceca367456_0001: lines 1-2931
- chunk_021acb23fa50_0002: lines 2932-5859
- chunk_59619c98f14b_0003: lines 5860-6114

## Synthesized Findings

### chunk_45ceca367456_0001 lines 1-2931

# Chunk Research: chunk_45ceca367456_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`
Line range: 1-2931

## Scope

This chunk is the opening portion of the generated AMD GC 11.0.0 register-default header. It starts with the AMD/MIT-style license and opens the include guard `_gc_11_0_0_DEFAULT_HEADER` at lines 23-24. Within the requested range it defines 2,793 `reg*_DEFAULT` preprocessor constants plus the include guard macro. The file is declarative: every hardware default is represented as a C preprocessor `#define` mapping a generated register-default symbol to a 32-bit hexadecimal literal.

The chunk is organized by generated `// addressBlock:` comments. Address blocks covered in whole or in part:

| Lines | Address block | Register-default macros |
| --- | --- | ---: |
| 27-453 | `gc_sdma0_sdma0dec` | 424 |
| 454-880 | `gc_sdma0_sdma1dec` | 424 |
| 881-925 | `gc_grbmdec` | 42 |
| 926-987 | `gc_cpdec` | 59 |
| 988-1018 | `gc_padec` | 28 |
| 1019-1053 | `gc_sqdec` | 32 |
| 1054-1109 | `gc_shsdec` | 53 |
| 1110-1121 | `gc_tpdec` | 9 |
| 1122-1136 | `gc_gdsdec` | 12 |
| 1137-1183 | `gc_rbdec` | 44 |
| 1184-1204 | `gc_gceadec2` | 18 |
| 1205-1209 | `gc_spipdec2` | 2 |
| 1210-1215 | `gc_gceadec3` | 3 |
| 1216-1222 | `gc_pmmdec` | 4 |
| 1223-1228 | `gc_utcl1dec` | 3 |
| 1229-1252 | `gc_gcvmsharedpfdec` | 21 |
| 1253-1303 | `gc_gcvml2pfdec` | 48 |
| 1304-1314 | `gc_gcvmsharedvcdec` | 8 |
| 1315-1537 | `gc_gcvml2vcdec` | 220 |
| 1538-1595 | `gc_gceadec` | 55 |
| 1596-1820 | `gc_shdec` | 222 |
| 1821-2056 | `gc_cppdec` | 233 |
| 2057-2076 | `gc_spipdec` | 17 |
| 2077-2148 | `gc_cpphqddec` | 69 |
| 2149-2163 | `gc_tcpdec` | 12 |
| 2164-2252 | `gc_gdspdec` | 86 |
| 2253-2774 | `gc_gfxdec0` | 519 |
| 2775-2781 | `gc_pfvf_cpdec` | 4 |
| 2782-2786 | `gc_pfvf_grbmdec` | 2 |
| 2787-2819 | `gc_pfvf_padec` | 30 |
| 2820-2841 | `gc_pfvfdec_rlc` | 19 |
| 2842-2854 | `gc_pfvf_sqdec` | 10 |
| 2855-2859 | `gc_pfonly_cpdec` | 2 |
| 2860-2865 | `gc_pfonly_cpphqddec` | 3 |
| 2866-2897 | `gc_rmi_rmidec` | 29 |
| 2898-2914 | `gc_pfonly_didtdec` | 14 |
| 2915-2924 | `gc_pfonly_spidec` | 7 |
| 2925-2931 | `gc_pfonly_utcl1dec` | 6 |

## APIs

The exported API is a flat macro namespace consumed by other AMDGPU register tables and initialization code:

- Include guard: `_gc_11_0_0_DEFAULT_HEADER`.
- Register default macros: `reg<REGISTER_NAME>_DEFAULT`, each expanding to a hexadecimal integer literal. Examples include `regSDMA0_CNTL_DEFAULT`, `regGRBM_CNTL_DEFAULT`, `regCP_RB_WPTR_POLL_CNTL_DEFAULT`, `regGCVM_CONTEXT0_CNTL_DEFAULT`, `regSPI_SHADER_PGM_RSRC4_PS_DEFAULT`, `regCP_HQD_PQ_CONTROL_DEFAULT`, `regPA_SC_RASTER_CONFIG_DEFAULT`, and `regSPI_FEATURE_CTRL_DEFAULT`.
- The macro names mirror hardware register names rather than defining typed C objects. There are no functions, structs, enums, inline helpers, or arrays in this chunk.

Major macro families visible in this range:

- SDMA defaults for two engines, `SDMA0` and `SDMA1`, each with common engine registers plus eight queue register groups (`QUEUE0` through `QUEUE7`). The two blocks are structurally parallel and share many values such as `CNTL` `0x00002440`, `CHICKEN_BITS` `0x0107d186`, queue `RB_CNTL` `0x00040800`, queue `IB_CNTL` `0x00000100`, and queue `RB_AQL_CNTL` `0x00004000`.
- GRBM/CP/CPF/CPC/CPG defaults for graphics register bus management and command processor status, thresholds, ring buffers, queue descriptors, doorbells, preemption, suspension, HPD, and debug/watch registers.
- Graphics pipeline defaults for PA/VGT/WD/IA/GE/SQ/SPI/TA/TD/GDS/RB/CB/DB register groups.
- GCEA and GCVM defaults for memory arbitration, VM apertures, L2 control, invalidation engines, page-table base/start/end ranges, and protection fault registers.
- Shader and compute defaults in `gc_shdec`, including per-stage SPI shader program/user-data defaults, compute dispatch/user-data defaults, static thread-management masks, and resource/control defaults.
- PF/VF and PF-only virtualization-sensitive defaults near the end of the chunk, including CP, GRBM, PA, RLC, SQ, CP HQD, RMI, DIDT, SPI, and part of UTCL1/GCRD.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control flow is the include guard opened at lines 23-24. The corresponding closing `#endif` is outside this line range, so this chunk alone is not a complete standalone header.

Consumers select values by naming the generated macros directly or through other generated register metadata. Any behavioral sequencing, register writes, masking, or conditional programming occurs in downstream driver code, not in this header.

## State And Data Semantics

The chunk encodes reset or default hardware state for GC 11.0.0 registers. Most defaults are zero, indicating disabled, unprogrammed, empty, idle, or clear state depending on the register. Nonzero defaults identify expected hardware reset configuration and are often repeated across related register groups.

Notable nonzero state patterns visible here:

- SDMA engine defaults configure base engine behavior, UTCL1 behavior, queue control, context status, AQL control, and diagnostic/status values. The SDMA queue defaults repeat for queues 0-7 in both engines.
- GRBM defaults include clocking/idle controls, trap masks, interrupt-credit/power controls, and UTCL2 invalidation range start/end values.
- CP defaults include command-processor free counts, header dump sentinels (`0xdef0def0`), ring/queue thresholds, queue availability/statistics defaults, suspend/DDID/HPD/HQD controls, interrupt routine high defaults, and busy hysteresis values.
- PA/VGT/GE defaults set DMA FIFO depths, primitive/shader array configuration, geometry rate controls, and safe interface register values.
- SQ/SPI defaults include shader queue configuration, interrupt mask defaults, wave lifetime limits, GDS credits, export/scoreboard buffer sizes, and wave-control pipe percentages.
- VM defaults include GCVM L2 control/protection/invalidation values, 16 context-control defaults, 18 invalidation engine request defaults, and repeated context page-table/address fragment defaults.
- GDS defaults include per-VMID size defaults and per-VMID GWS defaults.
- `gc_gfxdec0` covers a broad graphics context state surface: depth/stencil DB registers, scissor/viewport registers, PA/CB color target registers, CP context identity, VGT state, blend/color/depth controls, and rasterization/binning controls.
- PF/VF and PF-only blocks encode virtualization and privileged defaults, including RLC scheduler defaults, RMI routing/scoreboard/clock defaults, DIDT EDC throttle/stall patterns, and SPI feature controls.

## Dependencies

This header has no C includes and depends only on the C preprocessor. Its practical dependencies are generated naming contracts shared with sibling GC 11.0.0 register headers:

- Address/register offset headers are expected to define matching `reg*` register identifiers for the same hardware blocks.
- Shift/mask headers are expected to define bitfield semantics for decoding or composing these default literal values.
- AMDGPU initialization and golden-register programming paths may compare these `_DEFAULT` values with hardware-reset state or use them as baseline values when programming registers.

Because this file only provides literal defaults, it does not validate register existence, bitfield compatibility, ASIC stepping, virtualization mode, or firmware interactions by itself.

## Risks

- The chunk is generated and very large; manual edits risk silent hardware misconfiguration. A one-bit default change can alter queue setup, VM fault handling, shader dispatch behavior, clock/power behavior, or virtualization isolation.
- Macro namespace is global after inclusion. Name collisions are avoided only by the generated `reg..._DEFAULT` naming convention and the include guard.
- Many groups are repetitive (`SDMA0/1` queues, GCVM contexts/invalidation engines, GDS VMIDs, viewports, CB color slots). Mechanical copy/paste or generator bugs could produce plausible-looking but wrong values that are hard to spot in review.
- Several values are sentinel-like or all-bit masks, such as `0xdef0def0`, `0xffffffff`, and repeated `0x01fffe00`/`0x02f80000`. Downstream code must treat them as hardware-defined literals, not generic boolean or signed values.
- The requested range ends inside `gc_pfonly_utcl1dec`; code or reports that treat this chunk as a complete address block will miss one immediately following GCRD default and the later PF-only blocks.
- The include guard is opened but not closed in this chunk. Parsing this line range alone as a complete translation unit would fail unless the rest of the header is present.

## Unresolved Cross-Chunk References

- `gc_pfonly_utcl1dec` continues past the chunk boundary. Line 2932, outside this requested range, defines `regGCRD_CREDIT_SAFE_DEFAULT`; this should be handled by the next chunk.
- The file-level include guard closing `#endif` is outside this chunk.
- Later address blocks beginning after line 2931, including `gc_pfonly_pmmdec`, `gc_pfonly_tcpdec`, and subsequent GC 11.0.0 default groups, are not covered here but are part of the same generated header.
- Register offsets, bit masks, and any initialization code that consumes these defaults live in other files and are not visible in this chunk.


### chunk_021acb23fa50_0002 lines 2932-5859

# Chunk Research: chunk_021acb23fa50_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`
Line range: 2932-5859

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.0 register-default header. It contains C preprocessor constants for hardware reset/default values, grouped by `// addressBlock:` comments. The range starts at `regGCRD_CREDIT_SAFE_DEFAULT` inside the tail of the preceding `gc_pfonly_utcl1dec` block and ends mid-`gccacind` at `ixFIXED_PATTERN_PERF_COUNTER_5_DEFAULT`.

The content is data-only. It defines 2,805 `#define` macros in this range, with 612 nonzero defaults. There are no functions, structs, enums, inline helpers, conditionals, loops, or executable C statements.

## APIs And Data Defined

The exported API surface is the set of macro names ending in `_DEFAULT`. Consumers include this header and use these constants as seed values for hardware register programming, MQD setup, VM/MMU setup, performance counter setup, reset defaults, or firmware/virtualization register tables.

Visible address blocks and their main macro families are:

- Boundary carry-in from `gc_pfonly_utcl1dec`: `regGCRD_CREDIT_SAFE_DEFAULT`.
- `gc_pfonly_pmmdec`, `gc_pfonly_tcpdec`, `gc_pfonly_gdsdec`, and `gc_sedcdec`: PMM/GCR, TCP, GDS, and SEDC defaults such as `regGCR_GENERAL_CNTL_DEFAULT`, `regTCP_CNTL2_DEFAULT`, and `regSEDC_GL1_GL2_OVERRIDES_DEFAULT`.
- `gc_pfonly_gccacdec`: GC and shader-engine CAC/EDC/throttle/power-break defaults, including `regGC_CAC_CTRL_*_DEFAULT`, `regGC_EDC_*_DEFAULT`, `regGC_THROTTLE_*_DEFAULT`, many `regGC_CAC_WEIGHT_*_DEFAULT` and `regSE_CAC_WEIGHT_*_DEFAULT` macros, and CAC indirect index/data defaults.
- `gc_pfonly2_spidec`: SPI compute-unit resource reservation defaults for CUs 0-15 and enable registers.
- `gc_gfxudec`: broad graphics user-default registers for CP, GRBM, VGT, PA/SC, SQ, GDS, and SPI. Notable nonzero defaults include `regCP_DMA_CNTL_DEFAULT`, `regGRBM_GFX_INDEX_DEFAULT`, `regVGT_TF_RING_SIZE_DEFAULT`, and screen extent defaults.
- `gc_cprs64dec`: CP/MES RS64 and HQD/MQD/queue defaults. This block provides many defaults used by MES queue setup, including `regCP_HQD_EOP_CONTROL_DEFAULT`, `regCP_MQD_CONTROL_DEFAULT`, `regCP_HQD_PQ_CONTROL_DEFAULT`, `regCP_HQD_PERSISTENT_STATE_DEFAULT`, `regCP_HQD_IB_CONTROL_DEFAULT`, `regCP_HQD_IQ_TIMER_DEFAULT`, and `regCP_HQD_QUANTUM_DEFAULT`.
- `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, and `gc_gl1hdec`: GUS IO priority/queueing, GL1/GL2 cache, CH arbitration, and GL1H defaults.
- `gc_perfddec`, `gc_gcvml2perfddec`, `gc_gcvml2prdec`, `gc_sdma0_sdma0perfddec`, and `gc_sdma0_sdma1perfddec`: performance counter data/result registers, mostly zero-valued.
- `gc_perfsdec`, `gc_gcvml2perfsdec`, `gc_gcvml2pldec`, `gc_sdma0_sdma0perfsdec`, and `gc_sdma0_sdma1perfsdec`: performance counter select/config/mode defaults. Many select fields default to sentinel-like all-ones masks such as `0x000fffff` or `0x000003ff`, and result-control defaults commonly use `0x04000000`.
- `gc_gfx_imu_gfx_imudec`: GFX IMU command/message, interrupt priority, RAM access, reset/vector, telemetry, and gasket defaults.
- `gc_gdfll_gdfll_dec`, `gc_gdfll_se_gdfll_dec`, `gc_grtavfs_grtavfs_dec`, `gc_grtavfsdec`, and `gc_grtavfs_se_grtavfs_dec`: GDFLL EDC hysteresis and RTAVFS address/data/control defaults.
- `gc_rlcdec` and `gc_rlcsdec`: RLC/RLCS control, timers, counters, SRAM/DRAM addressing, CGCG, IMU interface, F32, and exception defaults.
- `gc_pwrdec`: clock-gating and power-control defaults for CGTS/CGTT/CGCG/ICG families and TA/SQC/SQG controls.
- `gc_cphypdec`, `gc_hypdec`, `gc_sdma0_sdma0hypdec`, `gc_sdma0_sdma1hypdec`, and `gc_gcvmsharedhvdec`: hypervisor/virtualization visible CP, GRBM, IH cookie, RLCV timer, SDMA self-load/F32, and per-VF VM framebuffer size/offset defaults.
- `gc_pspdec`, `gc_gcvml2pspdec`, and `gc_gfx_imu_gfx_imu_pspdec`: PSP-facing MES/RLC firmware violation registers, VM MARC base/reloc/length/mapping registers, translation fault controls, and GFX IMU RLC bootloader/I-RAM defaults.
- `gccacind`: indirect CAC accumulator and LUT defaults, ending in this chunk at `ixFIXED_PATTERN_PERF_COUNTER_5_DEFAULT`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual grouping by generated address block.

The indirect consuming flow is:

1. A GC 11.x implementation includes `gc_11_0_0_offset.h`, `gc_11_0_0_sh_mask.h`, and this default header.
2. Driver code initializes local variables or hardware queue descriptors from selected `*_DEFAULT` macros.
3. Code modifies specific fields with register-field helpers or writes the resulting value through MMIO/register access helpers.
4. Hardware observes those values as initial register programming, queue configuration, VM fault behavior, performance counter configuration, firmware boot setup, or virtualization state.

Concrete include consumers visible in this repository are `amdgpu/gfxhub_v3_0.c`, `amdgpu/sdma_v6_0.c`, `amdgpu/mes_v11_0.c`, `amdgpu/mes_v12_0.c`, and `amdgpu/mes_v12_1.c`.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its macros are compile-time constants.

State affected by consumers includes:

- MES/CP queue and MQD state through CP HQD/MQD defaults.
- GFX VM and GCVML2 behavior through VM L2, MARC, translation bypass, and fault-control defaults.
- SDMA setup through SDMA performance and hypervisor/self-load defaults.
- Power, clock, throttle, CAC, EDC, GDFLL, and RTAVFS behavior through nonzero control defaults.
- RLC/RLCS firmware, timer, exception, and CGCG-visible state.
- Performance monitor selection/configuration defaults across CP, graphics, GUS, GCVML2, and SDMA blocks.
- PSP/IMU firmware handoff state through bootloader, I-RAM, and PSP-visible register defaults.

Most macros are zero-valued reset defaults. The nonzero defaults are the high-risk values because they encode enabled bits, sentinel masks, timer intervals, initial priorities, base controls, and default remap/priority patterns.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`.
- Matching field masks and shifts are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`.
- Direct include users found in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`
- MES files use several CP defaults from this chunk when initializing MQD/HQD fields.
- `gfxhub_v3_0.c` uses VM/L2 defaults from this header family; some of those specific macros are outside this chunk, so the file-level dependency spans adjacent chunks too.
- `sdma_v6_0.c` includes this header family for SDMA defaults; this chunk contains SDMA performance/hypervisor defaults, while queue defaults used directly by that file may be in another chunk.

## Risks And Invariants

- Numeric values are an ASIC contract. Changing a single constant can silently alter hardware initialization even when C compilation still succeeds.
- Macro names are part of the API. Token-pasting and direct references depend on exact prefixes such as `reg` versus `ix`, block names, instance numbers, and `_DEFAULT` suffixes.
- The generated block order is not runtime control flow, but it is useful for auditability. Manual regrouping can hide whether a macro belongs to PF-only, PSP, hypervisor, performance, or indirect-register space.
- Many families are repeated by index or instance, such as `SE0`-`SE5`, CU 0-15 reservations, VMID/MARC entries 0-15, SDMA0/SDMA1, performance counter 0/1, and fixed-pattern counters. Off-by-one edits would compile but seed the wrong hardware lane or instance.
- All-zero defaults are common and intentional. A blanket "zero means unused" assumption would be wrong for status, counter, index/data, and firmware handoff registers.
- All-ones or mask-like defaults such as `0x000fffff`, `0xffffffff`, and `0x0001ffff` appear intentionally in performance select, address match, or VM mapping contexts; validators must distinguish these from accidental placeholder values.
- This chunk starts and ends at arbitrary line boundaries, not address-block boundaries. Chunk-local completeness checks will falsely flag incomplete blocks unless coordinated with neighboring chunks.

## Unresolved Cross-Chunk References

- The `gc_pfonly_utcl1dec` block begins before line 2932. This chunk only sees its final `regGCRD_CREDIT_SAFE_DEFAULT` macro; the rest of the UTCL1/GCRD defaults are in the previous chunk.
- The `gccacind` block continues after line 5859 with `ixFIXED_PATTERN_PERF_COUNTER_6_DEFAULT` through `ixHW_LUT_UPDATE_STATUS_DEFAULT`; `secacind`, `grtavfsind`, `sqind`, and the closing `#endif` are also outside this chunk.
- Field-level interpretation requires the matching `gc_11_0_0_sh_mask.h`; default values alone do not reveal which bits are enabled.
- Address-level interpretation requires the matching `gc_11_0_0_offset.h` and SOC15 base/index machinery; this header provides values but not register addresses.
- The generator or source database for this header is not visible here, so the authoritative reason for particular nonzero defaults, reserved fields, and repeated masks remains external.


### chunk_59619c98f14b_0003 lines 5860-6114

# Chunk Research: chunk_59619c98f14b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`
Line range: 5860-6114

## Scope

This chunk is the final slice of a generated AMD GC 11.0.0 register default-value header. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or runtime branches.

The visible API surface is a set of `#define` macros named `ix*_DEFAULT`, each binding a GC register-name macro family to a 32-bit reset/default value. The slice begins inside the tail of a preceding GC/CAC lookup/performance-counter area, defines complete `secacind` and `grtavfsind` default blocks, defines the start and full visible extent of the `sqind` defaults, and then closes the file-level include guard with `#endif`.

## API Surface

The exported API is macro-only. Consumers include this header alongside `gc_11_0_0_offset.h` and `gc_11_0_0_sh_mask.h` so they can pair a register's address, field masks/shifts, and reset/default value.

Visible macro groups:

- Tail of the preceding address block: `ixFIXED_PATTERN_PERF_COUNTER_6_DEFAULT` through `ixFIXED_PATTERN_PERF_COUNTER_10_DEFAULT`, plus `ixHW_LUT_UPDATE_STATUS_DEFAULT`, all defaulting to `0x00000000`.
- `secacind`: `ixSE_CAC_ID_DEFAULT` is `0x00000000`; `ixSE_CAC_CNTL_DEFAULT` is `0x000000ff`.
- `grtavfsind`: `ixRTAVFS_REG0_DEFAULT` through `ixRTAVFS_REG194_DEFAULT`, covering offsets `0x0000` through `0x00c2` in the matching offset header. Most entries are zero, but several patterned and calibration-looking defaults are nonzero.
- `sqind`: SQ debug and wave-state defaults from `ixSQ_DEBUG_STS_LOCAL_DEFAULT` through `ixSQ_WAVE_EXEC_HI_DEFAULT`, all defaulting to `0x00000000`.

Notable `grtavfsind` default patterns:

- `RTAVFS_REG0`-`RTAVFS_REG4`: `0x01000000`.
- `RTAVFS_REG5`-`RTAVFS_REG31`: `0x00000000`.
- `RTAVFS_REG32`-`RTAVFS_REG42`: `0x000000ff`.
- `RTAVFS_REG43`: `0xcccdbcdd`; `RTAVFS_REG44`: `0x2587d190`; `RTAVFS_REG46`: `0x000211cd`; `RTAVFS_REG47`: `0x000af12c`; `RTAVFS_REG48`: `0x00000010`; `RTAVFS_REG51`: `0x00000008`.
- `RTAVFS_REG54`-`RTAVFS_REG72`: `0x01000000`; `RTAVFS_REG73`-`RTAVFS_REG79`: `0x00000100`.
- `RTAVFS_REG80`-`RTAVFS_REG101`: `0x01000000`; `RTAVFS_REG102`-`RTAVFS_REG108`: `0x00000100`.
- `RTAVFS_REG109`-`RTAVFS_REG111`: `0x01000000`; `RTAVFS_REG112`-`RTAVFS_REG114`: `0x00000100`; `RTAVFS_REG115`-`RTAVFS_REG117`: `0x01000000`.
- `RTAVFS_REG118`-`RTAVFS_REG188`: `0x00000000`; `RTAVFS_REG189`: `0x0007d12c`; `RTAVFS_REG193`: `0x00000001`; surrounding `REG190`-`REG192` and `REG194` are zero.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. Finish the previous block's fixed-pattern performance-counter defaults.
2. Emit the `secacind` address block defaults.
3. Emit the full `grtavfsind` default table in increasing register-number order.
4. Emit the `sqind` defaults in the order used by the matching offset and shift/mask headers.
5. Close the include guard.

At runtime, these macros only affect behavior if included C code chooses to write, compare, or initialize hardware registers from the `_DEFAULT` values. The chunk itself performs no reads, writes, masking, or branching.

## State

The state represented here is hardware reset/default state, not mutable C state.

The `secacind` state appears to cover shader-engine CAC selection/control. The paired mask header shows `SE_CAC_ID` has `CAC_BLOCK_ID` and `CAC_SIGNAL_ID` fields, while `SE_CAC_CNTL` exposes a `CAC_THRESHOLD` field. This chunk sets the selected CAC ID to zero and the CAC threshold default to `0x00ff`.

The `grtavfsind` state is a dense RTAVFS register bank. The paired mask header identifies early fields as RTAVFS zone start/stop counts and zone enables. The nonzero patterns in this chunk look like generated hardware reset constants for zone counters, enable masks, thresholds, timing, and calibration/ripple-count related state, but this defaults header does not define units, legal values, or side effects.

The `sqind` state covers shader queue local debug and wave-context registers. Visible defaults zero debug status/control, active/idle wave slots, wave mode/status/trap status, allocation state, PC, scratch, HW IDs, POPS/scheduling state, instruction-buffer status, shader cycles, TTMP registers, `M0`, and `EXEC_LO/EXEC_HI`.

## Dependencies

The chunk depends on the enclosing header's include guard and generated-register naming conventions outside the range. It closes the file with `#endif` at line 6114, so the corresponding `#ifndef`/`#define` are earlier in the file.

Register addresses are external. The matching `gc_11_0_0_offset.h` defines:

- `ixSE_CAC_ID` and `ixSE_CAC_CNTL` at `secacind` offsets `0x0000` and `0x0001`.
- `ixRTAVFS_REG0` through `ixRTAVFS_REG194` at `grtavfsind` offsets `0x0000` through `0x00c2`.
- `ixSQ_DEBUG_STS_LOCAL` through `ixSQ_WAVE_EXEC_HI` in `sqind`, including `ixSQ_WAVE_TTMP0`, `ixSQ_WAVE_TTMP1`, `ixSQ_WAVE_TTMP3`-`ixSQ_WAVE_TTMP15`, `ixSQ_WAVE_M0`, and `ixSQ_WAVE_EXEC_LO/HI`.

Field meanings are external. The matching `gc_11_0_0_sh_mask.h` defines field masks/shifts for these registers, including `RTAVFSZONE*` fields, `RTAVFSRIPPLECNTREAD`, SQ busy/status fields, wave mode/status/trap fields, allocation fields, PC/scratch/HW-ID fields, TTMP full-width data fields, `M0`, and `EXEC_LO/HI`.

Known C translation units that include this default header include `amdgpu/mes_v11_0.c`, `amdgpu/mes_v12_0.c`, `amdgpu/mes_v12_1.c`, `amdgpu/sdma_v6_0.c`, and `amdgpu/gfxhub_v3_0.c`. This chunk alone does not show whether the specific macros in this line range are referenced directly by those consumers.

## Risks

- Boundary risk: lines 5860-5865 are the tail of a prior address block. The chunk does not show the block label or defaults for `FIXED_PATTERN_PERF_COUNTER_1`-`5`, so any grouped interpretation needs the previous chunk.
- File-end risk: line 6114 closes the include guard. Any merged per-file report must account for this chunk as the epilogue of the header.
- Generated-header drift risk: these default macros must stay synchronized with the paired offset and mask headers. A mismatched default can compile cleanly while causing wrong hardware initialization or diagnostics.
- Hardware-semantic risk: nonzero RTAVFS constants such as `0xcccdbcdd`, `0x2587d190`, `0x000211cd`, `0x000af12c`, and `0x0007d12c` are opaque in this header. The file does not identify whether they are calibration coefficients, timing counters, enable maps, or fuse-derived reset values.
- Variant risk: similar macro names exist in other GC generation default headers with different values. For example, visible cross-version defaults show `ixSE_CAC_CNTL_DEFAULT` as `0x000001fe` in some older GC headers while this chunk uses `0x000000ff`; consumers must include the ASIC-matched header.
- Sequence risk: the SQ TTMP defaults are not a contiguous `TTMP0`-`TTMP15` list. `SQ_WAVE_TTMP2` is absent from this GC 11.0.0 default slice and also absent from the matching GC 11.0.0 offset/mask header search, so downstream code should not assume a dense TTMP register sequence from these macros.
- Read/write risk: the `sqind` registers include status and debug-oriented wave-context state. This default header does not say which registers are read-only, write-only, indexed, self-clearing, or sensitive to active wave/debug selection.

## Unresolved Cross-Chunk References

- Previous chunk: the address block containing `ixFIXED_PATTERN_PERF_COUNTER_6_DEFAULT` through `ixHW_LUT_UPDATE_STATUS_DEFAULT` starts before line 5860, as do defaults for counters 1-5.
- Previous/file-level context: the include guard and any generated metadata are before this range; this chunk only shows the final `#endif`.
- External register context: consumers need `gc_11_0_0_offset.h` for register indices and `gc_11_0_0_sh_mask.h` for field layout. This chunk has values only.
- External driver context: direct read/write call sites for these exact defaults are not visible in this header. The including AMDGPU modules provide integration context, but this chunk does not show whether each default is used for programming, validation, reset comparison, or unused generated coverage.
- Hardware documentation context: RTAVFS field units, legal ranges, and side effects remain unresolved from this chunk.

