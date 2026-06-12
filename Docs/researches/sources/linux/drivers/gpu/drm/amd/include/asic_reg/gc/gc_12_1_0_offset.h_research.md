# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4837502d9c74_0001: lines 1-2453
- chunk_4496ce54028e_0002: lines 2454-4940
- chunk_8f1138ad8de1_0003: lines 4941-7416
- chunk_a2e0d4381946_0004: lines 7417-9897
- chunk_3f9e26687964_0005: lines 9898-12409
- chunk_b9455572a28d_0006: lines 12410-12418

## Synthesized Findings

### chunk_4837502d9c74_0001 lines 1-2453

# Chunk Research: chunk_4837502d9c74_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 1-2453

## Scope and Purpose

This chunk is the opening segment of the generated AMD GPU GC 12.1.0 register offset header. It contains the MIT-style AMD copyright/license preamble, the include guard `_gc_12_1_0_OFFSET_HEADER`, and the first 2,401 preprocessor definitions in the file. The definitions are symbolic register offsets and base-index selectors for SDMA-related GC address blocks.

The visible source is declarative, not executable C logic. Its exported API is a large macro namespace consumed by AMDGPU code and adjacent generated register-field headers to form MMIO register addresses, table entries, register programming sequences, diagnostics, and debug/performance counter access.

## Exported API Surface

The chunk exports preprocessor macros with two dominant forms:

- `reg...` register offset macros, for example `regSDMA0_SDMA_DEC_START`, `regSDMA0_SDMA_QUEUE0_RB_CNTL`, `regSDMA0_SDMA_VM_CTX_LO`, and `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA3`.
- `reg..._BASE_IDX` companion macros, which select the register base index used by AMDGPU register-access helpers.

The visible range defines 1,200 register-offset macros and 1,200 `_BASE_IDX` macros, plus the include guard macro. Every visible register macro has a base-index companion through the line-2453 cut point.

Address blocks visible in this chunk:

- Lines 28-1193: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec`, base address comment `0x4980`. This is the main `SDMA0` decode block with public SDMA control/status registers and queues 0-9.
- Lines 1196-1235: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmahypdec`, base address comment `0x3e200`. This exposes `SDMA0` virtualization/hypervisor context, public/context register type controls, VM control, and instruction-cache base/control registers. These use `_BASE_IDX` value `1`.
- Lines 1238-1241: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmapspdec`, base address comment `0x3f200`. This exposes `regSDMA0_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET` with `_BASE_IDX` value `1`.
- Lines 1244-1279: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmaperfsdec`, base address comment `0x37880`. This exposes SDMA0 performance counter configuration and selector registers with `_BASE_IDX` value `1`.
- Lines 1282-1311: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmaperfddec`, base address comment `0x35980`. This exposes SDMA0 performance counter low/high result registers with `_BASE_IDX` value `1`.
- Lines 1314-1317: `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmapwrdec`, base address comment `0x3c430`. This exposes `regSDMA0_GFX_ICG_SDMA_CTRL` with `_BASE_IDX` value `1`.
- Lines 1320-2453: start of `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec:1`, base address comment `0x6180`. This is the main `SDMA1` decode block, visible from general SDMA1 control/status registers through part of queue 9.

## Register Families in This Chunk

The `SDMA0` main block starts with global SDMA registers: decode start, MCU misc control, microcode revision, global timestamp low/high, power/control/cache/chicken bits, ring-buffer read-pointer fetch, IB offset fetch, program/status registers, HBM page configuration, freeze controls, process/global quantum, watchdog, queue status, ID/version, atomic controls, DCC, UTCL1 controls/status/invalidation/XNACK registers, error logging, dummy registers, MCU counter, CRD/RLC clock-gating controls, GPU IOV violation logs, TLBI/GCR control, invalid address capture, clock-gating status, scratch RAM, timestamp, queue reset/dequeue requests, CE control, RAS/poison/memhub controls.

The visible queue blocks are highly regular. For `SDMA0`, queues 0-9 are complete in this chunk. For `SDMA1`, queues 0-8 are complete, and queue 9 is partial. Each full queue block includes ring-buffer control/base/read/write pointer registers, read-pointer address registers, IB control/read-pointer/offset/base/size registers, doorbell/log/offset registers, context save area low/high registers, schedule/preempt/dummy controls, write-pointer polling address registers, AQL/minor pointer/context-switch controls, mid-command control/data slots, utilization low/high, wait threshold, MQD base/control, context status, and dummy registers.

The queue register offset pattern is regular but sparse: each queue has a stride-like layout with reserved gaps, including skips before `CONTEXT_SWITCH_STATUS` and between queue blocks. For `SDMA0`, queue 0 begins at offset `0x0200`, queue 9 ends at `0x044f`, and the following hypervisor block jumps to `0x5880`. For `SDMA1`, the equivalent public block starts at `0x0600`, queue 0 begins at `0x0800`, queue 8 ends at `0x0a13`, and the chunk ends in queue 9 at `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA3` offset `0x0a3f`.

## Control Flow and State Model

There is no runtime control flow in this chunk. The only compile-time control is the include guard:

- `#ifndef _gc_12_1_0_OFFSET_HEADER`
- `#define _gc_12_1_0_OFFSET_HEADER`

The closing `#endif` is outside this chunk, so consumers see this section only as part of the complete header. State is represented symbolically by constants that name hardware register locations. The stateful hardware concepts implied by the names include SDMA engine state, queue ring-buffer pointers, indirect-buffer state, doorbell state, VM/context state, performance counter state, error/poison/RAS state, clock/power gating state, scratch RAM access, and virtualization controls.

The `_BASE_IDX` values are part of the state-addressing contract. Public SDMA0 and SDMA1 main decode registers in this chunk use base index `0`; the SDMA0 hypervisor/PSP/performance/power blocks use base index `1`. Callers that combine a register offset with the wrong base index would address a different MMIO aperture.

## Dependencies and Integration Points

This header has no `#include` dependencies in the visible range. Its consumers are expected to include it alongside related generated headers, commonly mask/shift headers such as `gc_12_1_0_sh_mask.h` or AMDGPU register-access helper definitions. The macros are raw constants and depend on external code for:

- Choosing an MMIO aperture from `_BASE_IDX`.
- Combining base addresses and offsets into physical or logical register access operations.
- Applying field masks/shifts for individual register bitfields.
- Selecting the proper SDMA instance and queue number in higher-level driver logic.

The file path places it under `drivers/gpu/drm/amd/include/asic_reg/gc`, which indicates this is an ASIC-specific generated register description for AMD GC hardware, not portable driver logic.

## Risks and Edge Cases

The main risk is silent hardware misprogramming if any offset or `_BASE_IDX` value is stale, mistyped, or paired with the wrong register name. These macros are compile-time constants; ordinary compiler checks will not validate them against hardware.

The generated pattern is dense and repetitive, which makes manual review error-prone. Queue blocks have reserved gaps and non-contiguous addresses, so consumers must not infer every address linearly without respecting the explicit constants.

The same functional pattern appears for `SDMA0` and `SDMA1`, but with different offsets and address block comments. Copy/paste or generator errors could shift one instance without obvious syntax failures. The `SDMA1` block begins in this chunk but does not finish here, so cross-chunk validation is needed before treating the SDMA1 register set as complete.

The address block comments carry base addresses, while the macros carry offset-like values and `_BASE_IDX` values. Consumers should treat the macros as the authoritative compile-time interface and not parse comments for behavior.

## Unresolved Cross-Chunk References

The header guard is opened in this chunk but closed after line 2453. The final `#endif` and any later address blocks are outside this report.

The `SDMA1` main decode block is incomplete at the chunk boundary. This chunk ends at `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA3_BASE_IDX`; the remaining queue 9 definitions, any subsequent SDMA1 hypervisor/PSP/perf/power blocks, and later GC address blocks must be covered by following chunks.

Whole-file consumers and the merged per-file report should verify whether later chunks continue the same `SDMA1` queue pattern through `MIDCMD_DATA10`, utilization, MQD, context status, and dummy registers, and whether later blocks introduce additional non-SDMA GC register namespaces.


### chunk_4496ce54028e_0002 lines 2454-4940

# Chunk Research: chunk_4496ce54028e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 2454-4940

## Scope

This chunk is a generated AMD GC 12.1.0 register-offset header segment. It contains C preprocessor constants only: `reg...` register offset macros and paired `reg..._BASE_IDX` macros, grouped by generated `// addressBlock:` and `// base address:` comments. There are no functions, structs, enums, local variables, include directives, branches, loops, or executable statements in this range.

The range starts inside the tail of the `SDMA1_SDMA_QUEUE9` register family at `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA4` and ends at the first macro of the next CP GFX RS64 family, `regCP_GFX_RS64_INTERRUPT0`. It contains 2,399 visible `#define` lines. The chunk crosses many complete address blocks but its first and last logical families are incomplete because the requested line range cuts through generated block boundaries.

## APIs And Data Defined

The exported API surface is the macro namespace:

- `reg<REGISTER_NAME>` gives a generated register offset used by SOC15/GC register access helpers.
- `reg<REGISTER_NAME>_BASE_IDX` gives the companion base-index selector, either `0` or `1` in this chunk.
- Address-block comments describe the generated hardware decode block and a hardware base address, but they are comments and do not compile into symbols.

Visible address blocks and register families:

- Carry-in from an earlier SDMA1 queue block: lines 2454-2485 finish `SDMA1_SDMA_QUEUE9` mid-command data, utilization, wait threshold, MQD base/control/status, and dummy registers. These use base index `0`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmahypdec:1`: SDMA1 hypervisor and virtualization registers, including VM context, virtual reset request, public/context register type windows, VM control, MCU control, and instruction-cache base/control/op registers. These use base index `1`.
- `sdmapspdec:1`: `regSDMA1_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET`.
- `sdmaperfsdec:1` and `sdmaperfddec:1`: SDMA1 performance counter configuration/select registers and counter result low/high registers.
- `sdmapwrdec:1`: SDMA1 clock-gating control `regSDMA1_GFX_ICG_SDMA_CTRL`.
- `cpwd_grbmdec`: GRBM core control, status, interrupt, trap, read/write error, scratch, power, unit-disable, invalid-pipe, fence-range, and interface-control registers.
- `cpwd_cpdec`: CP/CPC/CPF debug/status, ring buffer, preemption, ROQ/STQ/MEQ thresholds and status, command index/data, interrupt, and privilege-violation registers.
- `cpwd_padec`: VGT/GE/WD/IA front-end FIFO depth, UTCL1 status/control, SA disable, status, and pipe-control registers.
- `cpwd_shdec`: compute dispatch setup and shader-state offsets, including dispatch dimensions/start/restart, program resource registers, VMID, user accumulators, user data 0-31, static thread management aliases, wave restore, relaunch aliases, dispatch tunnel/end, and reserved shader registers.
- `pfonly_gccacdec`: GC CAC, EDC, throttle, stall pattern, hysteresis, weighted data, indirect index/data, and per-domain CAC weight registers. This block uses base index `1`.
- `gc_ea_cpwd_gceadec`: EA/SDP arbitration, credit, reserve, backdoor credit/data/misc control, error status/log, invalid opcode, poison/parity injection/log, and enable registers.
- `cpwd_gcrdec`: GCR PIO and NHTOE control/data registers.
- `cpwd_cppdec`: a large CP graphics/front-end block covering interrupts, CU masks, UTCL1, ring-buffer aliases, VMID/priority, doorbell ranges, firmware F32 interrupts, program counter and interrupt routine bases, GFX HQD/MQD, CP DMA watchpoints, busy hysteresis, error-address logging, RCIU CAM aliases, timestamp offsets, SDMA command status, and soft reset controls.
- `cpwd_cpphqddec`: compute HQD/MQD queue state, including MQD base, HQD active/VMID/priority/quantum, PQ and IB base/read/write pointers, doorbell controls, dequeue/offload, atomics, HQ scheduler/status aliases, EOP, context save/suspend state, AQL, DDID, KD, and error/status registers.
- `cpwd_gfxdec0`: coherency destination bases, CP context/perf status, unmapped queue registers 0-63, unmapped doorbell, and queue bank registers.
- `cpwd_pfvf_grbmdec`: PF/VF GRBM graphics control and a `NOWHERE` sink register.
- `pfonly_cpdec`: CP fetcher and DFY command/data window registers.
- `pfonly_cpphqddec`: HPD/MES ROQ offset aliases and HPD status.
- `pfonly_gcrdec`: PF-only GCR general, target-disable, command/status, and spare registers.
- `cpwd_gfxudec`: user-visible CP, scratch, performance/stat counter, DMA, IB, DB, coherency, GRBM index, primitive/index/draw/dispatch, and geometry-engine offsets.
- `cpwd_cprs64dec`: CP MES and MEC RS64 register offsets, including program counter and trap vectors, interrupt enable/pending/data registers, scratch/status/cause/address registers, cycle/time counters, GP registers, local/instruction/scratch apertures, cache controls, perfcount, and exception/status registers. The chunk ends immediately after `regCP_GFX_RS64_INTERRUPT0`, so the following GFX RS64 registers are outside this range.

Several aliases intentionally share the same offset, for example `regCP_RB0_RPTR`/`regCP_RB_RPTR`, `regCOMPUTE_DESTINATION_EN_SE0`/`regCOMPUTE_STATIC_THREAD_MGMT_SE0`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, `regCP_HQD_HQ_SCHEDULER0`/`regCP_HQD_HQ_STATUS0`, `regSCRATCH_REG_ATOMIC`/`regSCRATCH_REG_CMPSWAP_ATOMIC`, and `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO`.

## Control Flow

There is no direct runtime control flow. The only ordering in this chunk is generated register-map ordering:

1. A GC 12.1.0 driver translation unit includes this offset header with `gc_12_1_0_sh_mask.h`.
2. Driver code references a `reg...` macro through helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, or register table macros.
3. The helper combines the register offset, base index, and SOC/IP instance information to form a hardware access.
4. Field masks/shifts from the companion shift/mask header are applied by the caller when a register is not written as a full raw value.

The generated sequence is still operationally important for code that iterates over contiguous register windows. For example, HQD/MQD save/restore code can depend on the apparent order from `regCP_MQD_BASE_ADDR` through later `regCP_HQD_*` offsets; alias and gap handling must remain deliberate.

## State And Data Effects

This header segment has no mutable C state and performs no reads or writes. Its constants describe persistent hardware address state for GC 12.1.0.

State affected by consumers includes:

- SDMA1 queue and virtualization state, including MQD locations, VM context, reset, and SDMA performance counters.
- GRBM global graphics status/control, scratch registers, trap/error reporting, unit-disable state, and instance-selection state.
- CP graphics and compute rings, queue descriptors, doorbells, ring read/write pointers, privilege violations, interrupt routing, and firmware program-counter state.
- Compute dispatch, shader program resources, user data, wave restore, relaunch, and static thread-management registers.
- Power, throttle, CAC, EDC, DIDT, stall-pattern, and clock-gating controls/counters.
- EA/GCR arbitration, credit, backdoor, and error-injection/logging state.
- User-visible CP statistics, scratch, DMA, indirect draw/dispatch, coherency, and geometry-engine state.
- MES/MEC RS64 microcontroller and firmware state, including trap vectors, local apertures, machine status/cause registers, timer/interrupt data, and cache operation controls.

The chunk itself does not indicate access permissions, reset values, bit layout, read/write side effects, or required programming order. Those semantics live in hardware documentation, generated companion headers, and AMDGPU consumer code.

## Dependencies

- Matching field definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`.
- The rest of `gc_12_1_0_offset.h` supplies the include guard, earlier SDMA1 queue registers, later CP GFX RS64 registers, and remaining generated blocks.
- Direct include consumers visible in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`
- KFD queue-management files include the companion shift/mask header and rely on the same GC 12.1 register contract through generated names and MQD/HQD layout expectations.
- Register helper dependencies include the AMDGPU SOC15 GC base-address machinery, not visible in this chunk. `_BASE_IDX` values are part of that contract and must stay aligned with generated IP base tables.

## Risks And Invariants

- Numeric offsets are an ASIC ABI. A one-value edit can compile cleanly while making the driver access the wrong hardware register.
- Every `reg...` offset macro should be treated as paired with its adjacent `reg..._BASE_IDX`; using the offset without the intended base index can target the wrong aperture.
- Base index transitions are meaningful. This chunk mixes base index `0` core CP/GRBM/PA/SH/HQD windows with base index `1` PF-only, per-XCD, SDMA1, GFX user, and RS64 windows.
- Alias offsets are intentional and semantic. Duplicate-offset checks or mechanical renames must not assume all repeated numeric values are bugs.
- Repeated indexed families are vulnerable to off-by-one mistakes: `COMPUTE_USER_DATA_0..31`, `CP_UNMAPPED_QUEUE0..63`, `CP_MES_INTERRUPT_DATA_16..31`, `CP_MEC_RS64_INTERRUPT_DATA_16..31`, `CP_MES_GP0..9`, and `CP_MEC_GP0..9`.
- Registers ending in `_LO`/`_HI` must remain paired when consumers program 64-bit addresses, timestamps, counters, trap vectors, local apertures, and queue pointers.
- Queue, doorbell, MQD/HQD, VMID, privilege, and interrupt registers are high-risk because they affect scheduling, isolation, and GPU command execution.
- This is generated source. Manual formatting, reordering, or selective cleanup can obscure generator parity and make future vendor updates harder to audit.

## Unresolved Cross-Chunk References

- Lines before 2454 contain the beginning of `SDMA1_SDMA_QUEUE9`, including ring buffer, IB, doorbell, CSA, scheduling, preempt, and earlier mid-command data registers. This chunk only sees the tail of that queue's register map.
- Lines after 4940 continue the `cpwd_cprs64dec` block with the rest of the CP GFX RS64 register family. This chunk only includes `regCP_GFX_RS64_INTERRUPT0` and none of its companion `_BASE_IDX` or following interrupt/cache/local-aperture registers.
- Field interpretation for every register in this chunk requires `gc_12_1_0_sh_mask.h`; offsets alone cannot identify bit meanings.
- Reset/default values are not provided here. Any initialization analysis must consult the matching default-value source or the C code that writes literal defaults.
- Access permissions, polling requirements, indirect-index protocols, firmware ownership, and virtualization restrictions are not visible in this generated offset slice.


### chunk_8f1138ad8de1_0003 lines 4941-7416

# Chunk Research: chunk_8f1138ad8de1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 4941-7416

## Scope

This chunk is a generated AMD GC 12.1.0 register-offset header slice. It contains only preprocessor constants and address-block comments: no functions, types, includes, conditionals, or executable code. The visible API surface is 1,200 register-offset macros plus 1,201 `_BASE_IDX` companion macros. The extra `_BASE_IDX` macro occurs because the range starts on `regCP_GFX_RS64_INTERRUPT0_BASE_IDX`; its matching offset macro is in the previous chunk.

The range begins inside the CP GFX RS64 address block and then covers CPWD channel/GLARB/performance blocks, RLC and RLCS blocks, PF/VF RLC access, power/security decode blocks, GFX IMU decode blocks, and the first part of SE GRBMH/PA decode metadata. It ends at `regGE_SPI_IF_SAFE_REG_BASE_IDX`, just before later PA registers and the following SQ decode block.

## APIs And Data Contract

Each hardware register exported here appears as:

- `regNAME`: a 32-bit register offset constant, expressed as a hex dword-register offset.
- `regNAME_BASE_IDX`: the address-space/base selector used by AMD register-access helpers.

Most macros in this range use `_BASE_IDX 1`, covering CPWD, RLC, PSP, power, IMU, and related privileged/XCD blocks. The final SE-local GRBMH and PA decode macros use `_BASE_IDX 0`, starting at `regGRBMH_CNTL` and continuing through `regGE_SPI_IF_SAFE_REG`.

Representative public constants include:

- CP GFX RS64 control and scratch/register windows: `regCP_GFX_RS64_INTR_EN0`, `regCP_GFX_RS64_LOCAL_INSTR_BASE_LO`, `regCP_GFX_RS64_GP0_LO0`, `regCP_GFX_RS64_DC_APERTURE0_BASE0`, and `regCP_GFX_RS64_INTERRUPT1`.
- Performance counters and selectors: `regCPG_PERFCOUNTER1_LO`, `regGRBM_PERFCOUNTER0_LO`, `regGE1_PERFCOUNTER0_SELECT`, `regRLC_SPM_PERFMON_CNTL`, and `regRLC_PERFCOUNTER0_SELECT`.
- Hypervisor/virtualization and firmware access: `regRLC_GPU_IOV_VF_ENABLE`, `regCP_HYP_PFP_UCODE_ADDR`, `regCP_MES_MIBASE_LO`, `regRLC_SAFE_MODE`, and `regGRBM_IOV_RANGE_ENABLE`.
- RLC/RLCS firmware, power, interrupt, and IMU communication registers: `regRLC_CNTL`, `regRLC_UCODE_CNTL`, `regRLC_GPM_THREAD_ENABLE`, `regRLC_RLCS_IMU_RLC_MSG_DATA0`, `regRLC_SMU_COMMAND`, and `regRLC_IMU_BOOTLOAD_SIZE`.
- GFX IMU mailboxes and controls: `regGFX_IMU_C2PMSG_0` through `regGFX_IMU_C2PMSG_47`, `regGFX_IMU_RLC_CMD`, `regGFX_IMU_PIC_INT_MASK`, `regGFX_IMU_TIMER0_CTRL0`, and `regGFX_IMU_RLC_BOOTLOADER_SIZE`.
- SE-local decode registers at the end: `regGRBMH_CNTL`, `regGRBMH_STATUS`, `regGRBMH_SYNC`, `regGE_RATE_CNTL_1`, `regCC_GC_SHADER_ARRAY_CONFIG`, and `regGE_SPI_IF_SAFE_REG`.

Consumers depend on the textual `reg...` naming convention and the numeric pairing with `_BASE_IDX`. AMDGPU code commonly token-pastes register names into accessor macros, so renaming a symbol or changing a base index is an ABI-like source compatibility change for in-tree register access code.

## Address Blocks Covered

The visible address-block comments partition the chunk as follows:

- The chunk starts inside the previous CP GFX RS64 block, continuing offsets around `0x2a01`-`0x2aac` for RS64 interrupt enables, local/data/instruction/scratch apertures, performance counters, machine/timer/general-purpose registers, instruction pointers, pending interrupts, and data-cache aperture windows.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_chdec`, base `0x33600`, defines CH/CHA/CHI/CHC arbitration, burst, credit, free-delay, override, control, and status offsets.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_glarbdec`, base `0x33c00`, mirrors that pattern for GLARB/GLARBA/GLARBI/GLARBC arbitration, burst, credit, status, and control offsets.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_perfddec`, base `0x34000`, exposes read/data-side performance counter low/high registers and latency-stat data for CP, GRBM, GE, GC EA CPWD, CHC, GLARB, RLC, GCR, and CHA families.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_perfsdec`, base `0x36000`, exposes performance counter selector/control registers, CP draw-window controls, RLC SPM perfmon ring/accumulator controls, RSPM request/return registers, and selector registers matching the data counters above.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gdfll_xvmin_xvmin_xvmin_reg_blk`, base `0x3a014`, contributes only `regXVMIN_XVMIN_WR_DATA`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_hypdec`, base `0x3e000`, defines RLC GPU IOV, SDMA status/busy, virtual-function doorbell, scheduler, semaphore, firmware RAM, GTS offset, pipe steering, hash, and user disable registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cphypdec`, base `0x3e000`, defines CP hypervisor context range, PFP/ME/MEC/MES ucode and instruction/data-cache base/bound registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_grbm_hypdec`, base `0x3eea0`, defines GRBM secure-register select/data, interrupt-cookie pointer, and SE/SA remap controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcdec`, base `0x3b000`, is the largest block in this chunk. It spans RLC core control/status, timers, interrupts, RAS/MCA, clock counters, RLCG and XT doorbells, power-gating and clock-gating controls, SRM, save/restore and firmware state, SPM delay/mask indirect registers, LX6/XT core state, SMU command arguments, and IMU bootload controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcsdec`, base `0x3b980`, defines RLCS decode start/end markers, exception/fence/power/IOV/IH/CP/SPM/SDMA interrupt registers, general and auxiliary registers, IMU/RLC message channels, IMU RAM windows, FED status, UTCL2/SE status snapshots, and memory power controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvfdec_rlc`, base `0x2a600`, exposes PF/VF-visible RLC safe mode, SPM interrupt/status, CSIB address/length, CP scheduler/EOF interrupt, spare interrupts, and VFI command/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pwrdec`, base `0x3c000`, defines busy masks, CGTT clock controls, ICG controls, HBM/LPDDR disable registers, and GLARB/GLARBC clock-gating controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pspdec` and `...cp_pspdec`, both base `0x3f000`, define GC EA CPWD security maps/error control, GRBM PSP/security/IOV CAM registers, RLC firewall violation/status registers, and CP MES/MEC/GFX RS64 debug memory index/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_ch_pwrdec`, base `0x3c3b0`, defines CH/CHA/CHC clock-gating override/control registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imudec`, base `0x38000`, defines GFX IMU C2P mailboxes, access controls, RLC/IMU command and status channels, scratch registers, timestamp offsets, PIC/IH interrupt controls, clock/reset/isolation controls, timers, fuse, RAM window, and fence/logging registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imu_pspdec`, base `0x3fe00`, defines IMU RLC bootloader address/size and I-RAM address/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmhdec`, base `0x8180`, defines GRBMH control, interface, status, FGCG, soft reset, read error, clock enable, invalid pipe, and sync registers.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec`, base `0x8800`, begins at the end of the chunk with GE rate controls, shader-array config, SE status, and SPI safe-register metadata.

## Control Flow

There is no local control flow. Runtime behavior is provided by other AMDGPU code that includes this header and performs MMIO or indirect register access. The typical external flow is:

1. Driver code selects a block or hardware instance using the register's base index and surrounding IP discovery data.
2. A register helper macro expands a `reg...` symbol from this header into an offset and address space.
3. The driver reads, writes, or read-modify-writes the register.
4. Hardware side effects occur in the CP, RLC, RLC secure, IMU, power, PSP/security, GRBMH, or PA block.

This chunk does not define sequencing rules for firmware upload, clock/power transitions, interrupt acknowledgement, virtualization handshakes, or safe-mode entry. Those requirements must be inferred from the hardware programming model and the driver code that consumes these offsets.

## State And Semantics

The state represented here is hardware-visible register address state, not software-owned storage. Important state families visible in this range include:

- CP RS64 and CP hypervisor state: interrupt enables/status, instruction/data/local/scratch aperture bases and masks, microcode address/data windows, instruction/data cache bases and bounds, and MES/MEC debug-memory indexing.
- Performance-monitor state: counter data registers, event selectors, latency-stat selectors/data, draw-window masks, and RLC SPM ring/accumulation/RSPM state.
- RLC power/firmware state: core status/control, GPM timer/thread controls, power-gating and clock-gating controls, SRM/LX6/XT status, save/restore windows, doorbells, SMU command mailboxes, and IMU bootload address/size.
- Virtualization/security state: RLC GPU IOV scheduler and VF masks, SDMA busy/status snapshots, GRBM IOV range controls, source-ID CAMs, firewall violation registers, security maps, and user disable controls.
- IMU state: C2P message mailboxes, RLC-to-IMU and IMU-to-RLC command/status registers, scratch registers, PIC/IH interrupt controls, reset/isolation controls, timers, DPM, RAM windows, and bootloader/I-RAM registers.
- SE-local state: GRBMH control/status/reset/error/sync and early PA/GE shader-array and safe-register offsets.

Offset aliases are visible and appear intentional. Examples include `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` at `0x5814`, `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` at `0x5816`, `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO` at `0x5850`, `regCP_MEC_DC_BASE_LO` and `regCP_MEC_MDBASE_LO` at `0x5870`, and `regRLC_GPM_STAT` and `regRLC_RLCS_GPM_STAT` at `0x4e6c`. Consumers must treat these as semantic aliases over the same offset rather than duplicate-definition errors.

## Dependencies

This header depends on the generated AMD register naming scheme used across `drivers/gpu/drm/amd/include/asic_reg`. It is normally consumed together with matching shift/mask headers for the same IP version and by AMDGPU register access macros that know how to combine an offset with a base index. The constants are not self-sufficient for hardware access because they do not encode field layout, instance selection, register protection rules, or side-effect semantics.

The address-block comments are also dependency hints: blocks with the same base address, such as `hypdec` and `cphypdec` at `0x3e000` or `pspdec` and `cp_pspdec` at `0x3f000`, expose different symbolic views into overlapping decode regions. Code generators, documentation tooling, and static analyzers should preserve block context when grouping or deduplicating symbols.

## Risks

- The chunk boundary starts with a dangling `_BASE_IDX` macro for `regCP_GFX_RS64_INTERRUPT0`; any chunk-local parser expecting offset/base pairs will report an unmatched base-index macro unless it consults the previous chunk.
- The chunk boundary ends inside the PA decode block. `regGE_SPI_IF_SAFE_REG` is complete, but subsequent PA registers such as `regGE_PA_IF_SAFE_REG` and `regPA_SU_DEBUG_CNTL` are outside this range.
- Duplicate numeric offsets are normal aliases in this header. Tools that build a one-to-one map from offset to register name can lose semantic names or incorrectly flag conflicts.
- Most macros use `_BASE_IDX 1`, but the final GRBMH/PA macros use `_BASE_IDX 0`. Blindly applying one base index to the whole chunk would misaddress SE-local registers.
- Several register names imply high-impact hardware side effects, including firmware RAM access, bootloader address/size, safe mode, power/reset/isolation controls, virtualization scheduler state, security/firewall controls, and interrupt status/clear paths. The offset header gives no access ordering or privilege constraints.
- The performance selector/data blocks are split across `perfddec` and `perfsdec`; selecting an event and reading its counter requires external code to pair the right selector, counter, and block.

## Unresolved Cross-Chunk References

- The containing CP GFX RS64 address-block comment and `regCP_GFX_RS64_INTERRUPT0` offset macro precede line 4941. This chunk only sees its `_BASE_IDX` companion and later RS64 registers.
- Additional CP/MEC RS64 interrupt-data definitions immediately precede this chunk and likely belong to the same broad command-processor register region.
- The PA decode block continues after line 7416 with additional GE/PA registers, and the SQ decode block starts after that. Any per-block summary for `gfx_se_padec` must merge this chunk with the next chunk.
- Matching bitfield shift/mask definitions are not in this offset header slice. Cross-references to field-level semantics require the corresponding `gc_12_1_0_sh_mask.h` chunk or other generated headers.
- Runtime consumers are outside this file. Confirmation of which offsets are read-only, write-only, protected, or ordered requires driver source that includes this header and the hardware spec/generator source.


### chunk_a2e0d4381946_0004 lines 7417-9897

# Chunk Research: chunk_a2e0d4381946_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 7417-9897

## Scope

This chunk is a generated AMD GPU GC 12.1.0 register offset header segment. It contains C preprocessor definitions only: each visible hardware register is exported as a `reg...` offset macro, and almost every register has a paired `reg..._BASE_IDX` macro. There are no functions, structs, enums, variables, includes, or executable statements in this range.

The first lines continue the `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec` block that began before line 7417, covering the tail of GE/PA debug and status registers. The chunk then spans shader queue, shader export/interpolator, texture, render backend, shader programming, privileged/PF-only controls, user-config graphics registers, and the beginning of compute WGS dispatch registers. It ends inside `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` at `regWGS_COMPUTE_PGM_LO`.

## APIs And Exports

The public API surface is the set of generated register-address macros consumed by AMDGPU register access code. Downstream code can use these symbols with register read/write helpers and companion bitfield shift/mask headers for the same ASIC generation.

Visible exports include 1,201 register macros and 1,200 `_BASE_IDX` macros. The mismatch is because the final visible line is `regWGS_COMPUTE_PGM_LO`; its `_BASE_IDX` companion is just outside the requested range. The most prominent macro families are `PA_*`, `SPI_*`, `CB_*`, `DB_*`, `TCP_*`, `SQ*`, `RMI_*`, `SX_*`, `UTCL1_*`, `WGS_*`, and related GE/VGT/TA/TD/TXA/VC/LDS controls.

Major exported groups:

- Tail of `padec`: `regGE_PA_IF_SAFE_REG`, `regPA_SU_DEBUG_CNTL`, `regPA_CL_CNTL_STATUS`, `regPA_CL_ENHANCE`, `regPA_CL_RESET_DEBUG`, `regPA_SU_CNTL_STATUS`, `regPA_SC_FIFO_DEPTH_CNTL`, `regPA_PH_DEBUG_CNTL`, and `regPA_SC_DEBUG_CNTL`.
- SQ/SQC/SQG controls: shader queue configuration, arbitration, dynamic VGPR, shader cycle counters, host trap status, GL1X status/control, interrupt controls, watchpoint address/control registers, UTCL0 retry/status controls, VMID FED status/clear, PIT controls, indirect index/data, command, timeout, and SQC cache/retry controls.
- SX/SPI shader-interpolator and shader-input controls: SX busy/debug registers, SPI debug/DSM/EDC/readback registers, pixel shader wave ID, scratch status, barycentric controls, attribute/control registers, compute and GS wave controls, and CS crawler configuration.
- TD/TA texture path controls: TD/TA throttling, debug, status, perf counter, and scratch registers.
- DB/CB/render-backend controls: DB debug/mux/perf, Z/stencil FMT/status/debug, CB debug/perf/color backend controls, cache eviction points, RMI-to-backend routing, shader mask/read controls, color buffer target metadata, blend constants, and color-memory info registers.
- RMI and UTCL1 controls: RMI general/broadcast/snoop/crossbar/redundancy controls, RB-to-UTCL1 pipe programming, MCB data, UTCL1 controls, VMID controls, and status.
- Shader program setup under `shdec`: PS/GS/HS program addresses, checksums, resource registers, user data 0-31 arrays, request controls, meshlet controls, and user accumulator registers.
- SPI arbitration and context controls under `spipdec`: arbitration priority, work-class percentages, debug/VMID, compute queue reset, context-save status, and DIDT typemask.
- User-config graphics state under `gfxdec0`: render/depth/stencil state, scissor and viewport arrays, user clip planes, VRS state, viewport scale/offset/Z ranges, shader resource controls, SPI PS inputs, blend constants, render target color/depth/stencil base addresses, SX MRT blend/ROP controls, VGT controls, GE controls, PA state counters, and CB memory info registers.
- PF/VF and PF-only controls: PA/SQ PF/VF virtual function controls, SQ indirect user access, SPI debug/checkpoint/context-save controls, UTCL1 identity-mode controls, TCP invalidation/cache/hash controls, LDS configuration, and SPI per-CU resource reserve programming.
- User-data/trap/dispatch tail: thread-trace userdata, SQC cache control, TA CS BC base address, DB occlusion counters, SPI config/throttle/attribute/WGS launch controls, and the beginning of WGS compute dispatch dimensions/program address setup.

## Address Blocks

The range is organized by generated `// addressBlock:` and `// base address:` comments:

- Continuation before line 7437: tail of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec`, base `0x8800`, with 9 visible register macros from `regGE_PA_IF_SAFE_REG` through `regPA_SC_DEBUG_CNTL`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_sqdec`, base `0x8c00`, lines 7437-7560: 60 SQ/SQC/SQG/SP/CC register offsets from `regSQ_CONFIG` through `regSQC_UTCL0_CNTL2`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_shsdec`, base `0x9000`, lines 7561-7760: 98 SX and SPI shader/front-end debug, interpolation, and control offsets from `regSX_DEBUG_BUSY` through `regSPI_CS_CRAWLER_CONFIG`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_tpdec`, base `0x9400`, lines 7761-7790: 13 TD/TA texture path offsets from `regTD_CNTL` through `regTA_SCRATCH`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_rbdec`, base `0x9800`, lines 7791-7868: 37 DB/CB render-backend debug, perf, and cache offsets from `regDB_DEBUG` through `regCB_CACHE_EVICT_POINTS`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_spipdec2`, base `0x9c80`, lines 7869-7876: `regSPI_PQEV_CTRL` and `regSPI_EXP_THROTTLE_CTRL`.
- `CHIP_XCD_gfxip_xcc_gfx_se_rmi_gfx_se_rmidec`, base `0x2e200`, lines 7877-7940: 30 RMI/RB/CC routing and redundancy offsets from `regRMI_GENERAL_CNTL` through `regCC_RMI_REDUNDANCY`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_utcl1dec`, base `0x9fb0`, lines 7941-7952: 4 UTCL1 control/status offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_shdec`, base `0xb000`, lines 7953-8246: 145 shader program/user-data offsets for PS, GS/ES, and HS/LS.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_spipdec`, base `0xc700`, lines 8247-8290: 20 SPI arbitration, queue reset, and context/debug offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_tcpdec`, base `0xca80`, lines 8291-8318: 12 TCP watchpoint address/control offsets for watch slots 0-3.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxdec0`, base `0x28000`, lines 8319-9380: 529 user-config graphics offsets, dominated by PA viewport/scissor/clip/VRS state, CB color target state, DB depth/stencil state, SPI PS input state, and SX/VGT/GE controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_padec`, base `0x2a500`, lines 9381-9454: 35 PF/VF PA/GE/SC controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_sqdec`, base `0x2a780`, lines 9455-9484: 13 PF/VF SQ runtime, debug, and user-indirect controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_spidec`, base `0x2e500`, lines 9485-9516: 14 PF-only SPI debug, checkpoint, and compute wavefront context-save controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_utcl1dec`, base `0x2e600`, lines 9517-9550: 15 PF-only UTCL1 control and identity-mode offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_tcpdec`, base `0x2ef40`, lines 9551-9648: 47 PF-only TCP invalidation, cache, hash-mask, counter, and LDS offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_spidec`, base `0x2f000`, lines 9649-9716: 32 SPI resource reserve and enable offsets for CU 0-15.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly2_tcpdec`, base `0x2f4c0`, lines 9717-9748: 14 TCP UTCL0 retry/thrashing and TXA/VC congestion controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxudec`, base `0x30000`, lines 9749-9870: 59 user-data/trap/ring/cache/counter/SPI config offsets.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`, base `0x31a00`, lines 9871-9897: beginning of WGS compute dispatch setup, 13 visible offsets from `regWGS_COMPUTE_DISPATCH_INITIATOR` through `regWGS_COMPUTE_PGM_LO`.

## Control Flow

There is no runtime control flow. The only "flow" is preprocessor substitution at compile time: including code sees macro names expanded to numeric offsets and base-index constants. Source order follows the generated hardware register map and groups offsets by address-block comments.

The visible address-map order is not globally monotonic by numeric offset because some blocks move between base-index spaces and different base-address windows. For example, the chunk has early offsets around `0x10a0`, then user-config `gfxdec0` offsets restart at `0x0000` with `_BASE_IDX 1`.

## State Model

This chunk models GPU hardware state indirectly. Each `reg...` macro names an MMIO/register offset for GC 12.1.0, and each `_BASE_IDX` macro selects the generated base-index table entry used by AMDGPU register helpers. The first 400 visible `_BASE_IDX` macros are `0`; starting at `regRMI_GENERAL_CNTL_BASE_IDX` and for the later high-base regions, 800 visible `_BASE_IDX` macros are `1`.

The state represented includes:

- Shader queue and scheduler state: SQ/SQC/SQG arbitration, trap/watchpoint, indirect access, wave/PIT/timeout, and UTCL0 retry/status controls.
- Shader program state: PS/GS/ES/HS/LS program address/resource registers, user-data arrays, request controls, accumulators, and meshlet controls.
- Pixel/raster state: PA viewport/scissor arrays, clip rectangles, user clip planes, VRS surfaces/rates, raster config, screen extents, trap-screen registers, and line-stipple state.
- Depth/color backend state: DB depth/stencil read/write bases and controls, occlusion counters, CB color target bases/views/masks/DCC/compression info, blend constants, ROP/blend controls, and cache controls.
- Texture/cache/translation state: TCP watchpoints, invalidation, cache flush/status, cache counters, hash masks, UTCL0 retry controls, UTCL1 identity/control/status, and SQC cache controls.
- Privileged/SR-IOV state: PF/VF PA/SQ controls, PF-only SPI/UTCL1/TCP controls, and SPI CU-level resource reserve controls.
- Compute launch state: WGS dispatch dimensions, start coordinates, thread counts, pipeline/perf enable, and the first program address register.

No duplicate register-offset aliases were visible inside this line range. Some repeated conceptual arrays are represented as distinct macro names, such as viewport/scissor slots 0-15, shader user data 0-31, CB color targets 0-7, TCP watch slots 0-3, SPI resource reserve CU 0-15, and WGS X/Y/Z dimension fields.

## Dependencies

This header fragment depends on the generated AMD GC 12.1.0 register database and naming convention. It does not include other files in this range, but it is normally useful only together with AMDGPU register access macros and the matching `gc_12_1_0_sh_mask.h`-style companion headers that define bit shifts and masks for many of these registers.

The dependency direction is outward: driver implementation code depends on these macros to address hardware registers, while this chunk itself has no C-level type, function, or include dependencies. Correct interpretation of offsets also depends on the base-address/index mapping used by the AMDGPU ASIC support code; the raw offset constants alone do not encode the full MMIO address.

## Risks

- Any incorrect offset or base index can redirect a register read/write to the wrong GPU register. In this chunk that could affect shader dispatch/programming, render target/depth state, cache invalidation, UTCL retry behavior, SR-IOV isolation controls, or WGS compute launch.
- The `gfxdec0` block restarts at low offsets with `_BASE_IDX 1`; code that assumes offset monotonicity or ignores `_BASE_IDX` could misaddress these registers.
- The first and last blocks are incomplete in this chunk. A merged report must avoid treating the visible `padec` tail or `comp_wgsdec` prefix as full block coverage.
- Generated array-like runs are easy to damage with manual edits. Missing one slot in viewport/scissor, shader user data, color target, TCP watch, or CU-reserve sequences can cause subtle feature-specific failures.
- This is generated hardware metadata. Manual fixes should generally be made in the source register description/generator and regenerated, rather than patched ad hoc in the header.

## Unresolved Cross-Chunk References

- The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec` block begins before line 7417; preceding GE/PA macros and the block's full context are outside this chunk.
- The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` block continues after line 9897. The `_BASE_IDX` for `regWGS_COMPUTE_PGM_LO` and later WGS compute program, VMID, resource-limit, destination/static thread management, scratch, restart, and dispatch status registers must be resolved from the next chunk.
- File-level include guards, license/provenance comments, and any full-file generation metadata are outside this range.
- Bitfield shift/mask definitions and semantic meanings for individual register bits are not present in this offset header chunk and must be resolved from companion generated headers or hardware documentation.


### chunk_3f9e26687964_0005 lines 9898-12409

# Chunk Research: chunk_3f9e26687964_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 9898-12409

## Scope

This chunk covers part of a generated AMD GC 12.1.0 register offset header. It contains preprocessor constants only: register-address macros and matching `*_BASE_IDX` macros, plus `// addressBlock` and `// base address` comments that group those macros by hardware decode block. There are no functions, structs, enums, executable statements, branches, loops, or direct MMIO accesses in this range.

The slice begins in the middle of `addressBlock: CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` from line 9871, with the visible first line being `regWGS_COMPUTE_PGM_LO_BASE_IDX`. It then covers WGS, GL1, SE CAC, performance counter, power/clock, hypervisor, GCVM/GCMC/UTCL2, ATC L2, L2 TLB, PSP, and SQ indexed-register offset definitions. The slice ends inside the `gfx_se_sqind` indexed-register block at `ixSQ_WAVE_TTMP12`; later SQ indexed registers and the file's include-guard close are outside this chunk.

The chunk contains 2,392 `#define` lines: 1,218 register or indexed-register offset definitions and 1,174 `*_BASE_IDX` definitions. The count is uneven because the SQ indexed-register macros at the end do not use `*_BASE_IDX` companions and because the chunk starts on a `*_BASE_IDX` line whose matching offset macro is in the previous chunk.

## APIs and Entry Points

There are no C-callable entry points. The API exported by this chunk is the set of exact preprocessor tokens used by AMDGPU code and generated register helpers.

The main naming contracts are:

- `reg<NAME>` macros define numeric register offsets within an address block.
- `reg<NAME>_BASE_IDX` macros define the register base index used with generated AMD register access helpers; visible values are primarily `1`, while earlier file blocks use other base indices.
- `ixSQ_<NAME>` macros define SQ indexed-register offsets for the `gfx_se_sqind` address space and do not have visible `*_BASE_IDX` companions in this range.

Visible macro families include:

- `regWGS_*` for workgroup scheduler compute dispatch, microcode, suspend/resume, debugging, trap, watchdog, queue, configuration, and status state.
- `regGL1*`, `regGL1A*`, `regGL1C*`, `regGL1X*`, and `regGL1XA*` for GL1 arbitration, miss tracking, cache/debug controls, clock-gating controls, and performance counters.
- `regSE_*`, `regDIDT_*`, `regSPI_*`, `regSQ*`, `regTA*`, `regTD*`, `regTCP*`, `regSX*`, `regCB_*`, `regDB_*`, `regPC_*`, and `regPA_*` for shader-engine power/CAC/performance/control blocks.
- `regGCMC_*`, `regGCVM_*`, `regGCVML2_*`, `regGCUTCL2_*`, `regGCUTC_*`, `regUTCL1_*`, `regRMI_*`, `regGC_ATC_L2_*`, and `regGC_L2TLB_*` for virtual memory, GPU MMU, UTCL2/L2 TLB, ATC L2, RMI, translation/fault, apertures, and perf/debug state.
- `ixSQ_WAVE_*` and `ixSQ_DEBUG_*` for indexed SQ wavefront debug, state, status, allocation, TTMP, program counter, and exception/trap inspection.

## Address Block Inventory

Visible block boundaries and themes:

- Lines 9898-10028: tail of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`, base address `0x31a00` from the previous chunk. This visible tail covers WGS compute program/dispatch/user-data, static-thread-management, relaunch, trap, queue, config, watchdog, debug, perf, and timestamp offsets.
- Lines 10031-10300: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_wgsdec`, base `0x31c00`, covering WGS interrupt/error, endian, generator base, ME1 microcode, suspend context save, DDID, RS64, FW, trap, config, watchdog, interrupt, queue, debug, and status offsets.
- Lines 10303-10356: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gl1dec`, base `0x33400`, covering GL1 arbitration, miss tracking, interface, cache control, and GL1X/GL1XC controls.
- Lines 10359-10478: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_secacdec`, base `0x2f1c0`, covering SE CAC, DIDT, SPI/SQ/TA/TD/TCP/SX/CB/DB power and tuning controls, plus indexed CAC access registers.
- Lines 10481-10884: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_perfddec`, base `0x34000`, covering low/high performance counter result registers for GE2, SPI, SQG, SQ, TA, TD, TCP, SX, CB, DB, PC, PA, and GL1 instances.
- Lines 10887-11282: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_perfsdec`, base `0x36000`, covering performance-counter select and select1 registers for the same shader-engine subblocks.
- Lines 11285-11366: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pwrdec`, base `0x3c000`, covering GFX ICG clock controls, CGTT controls, SQ clock status, and GRBMH clock controls.
- Lines 11369-11380: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_sc_pwrdec`, base `0x3c344`, covering SC clock controls.
- Lines 11383-11396: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gl1_pwrdec`, base `0x3c364`, covering GL1C/GL1A/GL1XA ICG clock controls.
- Lines 11399-11414: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_hypdec`, base `0x3e000`, covering GL1 pipe steering, GRBMH remap, and user shader-rate configuration.
- Lines 11417-11426: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmh_hypdec`, base `0x3ee80`, covering GRBMH WGP/RB SA remap controls.
- Lines 11429-11570: PF GCVM/UTCL2 blocks at bases `0xa000`, `0xa090`, and `0xa1d0`, covering VM system aperture defaults, fault status, GCVM L2 controls, protection fault defaults, range protection, fault interrupt/status, and L2 TLB status/retry controls.
- Lines 11573-12060: VC/VF GCVM and TLB blocks at bases `0xa210`, `0xa250`, `0xa5d0`, and `0xa5e0`, covering frame-buffer location, AGP apertures, MM hub controls, GCVM context 0-15 controls/page-table bases/range/fragment sizes, PCIE atomic capability, and atomic retry enablement.
- Lines 12063-12190: performance result/config blocks for GCMC/GCUTCL2, ATC L2, and L2 TLB at bases `0x35380`, `0x353c0`, `0x353f0`, `0x37b00`, `0x37b60`, and `0x37c50`.
- Lines 12193-12360: HV, ATC L2, L2 TLB, PSP, and shared VM blocks at bases `0x3e800`, `0x3e9f0`, `0x3eb20`, `0x3f900`, `0x3f950`, and `0x3fa00`, covering ATS, VM DRAM bounds, XGMI/GPUIOV, APT/cacheable/local system memory ranges, ATC L2 cache/fault registers, TMZ, translation bypass, IOMMU controls, fault controls, VF frame-buffer size offsets, local FB locks, and CAM ECC controls.
- Lines 12363-12409: `gfx_se_sqind`, base `0x0`, covering SQ indexed debug/status/wave state macros through `ixSQ_WAVE_TTMP12`.

## Control Flow

There is no executable control flow. The ordering is declarative and generated:

1. An address-block comment declares the hardware decode region and base address.
2. Register offset macros are emitted in ascending or hardware-defined order.
3. Most `reg*` offset macros are immediately followed by a matching `*_BASE_IDX` macro.
4. The final `ixSQ_*` indexed-register section emits indexed offsets without visible base-index companions.

Downstream control flow is outside this chunk: C code includes this header, passes these constants to AMDGPU register read/write helpers, and uses separate shift/mask headers for bitfield construction. This chunk does not encode access sequencing, polling loops, reset behavior, write-one-to-clear behavior, or field-level validation.

## State and Data Model

The represented state is GPU hardware register addressability, not software-owned mutable state.

Major visible state areas are:

- WGS compute state: program low/high addresses, dispatch packet and scratch bases, program resources, VMID, resource limits, destination/static thread management, temporary ring size, relaunch/wave restore, user data, trap/debug, microcode, suspend/resume, DDID, RS64, context, FW, queue, watchdog, interrupts, status, busy, and debug addresses.
- Shader-engine cache/control state: GL1 arbitration, interface, cache control, miss tracking, GL1X/GL1XC controls, and GL1 pipe steering.
- Power, CAC, and clock state: SE CAC controls, DIDT/SPI/SQ/TA/TD/TCP/SX/CB/DB tuning registers, GFX ICG and CGTT clock controls, SC clock controls, and GL1 clock controls.
- Performance state: performance counter low/high result registers and selector registers for GE2, SPI, SQG, SQ, TA, TD, TCP, SX, CB, DB, PC, PA, GL1A/GL1C/GL1XA/GL1XC, GCUTCL2, ATC L2, and L2 TLB.
- GCVM and memory-translation state: system and frame-buffer apertures, AGP bounds, context controls, page-table base start/end, context faults, protection ranges, PTE cache fragment sizes, VM hub controls, PCIE atomic capability, retry-on-atomic controls, ATS, XGMI/GPUIOV, IOMMU controls, translation bypass, fault controls, and local system memory/cacheable ranges.
- ATC L2 and L2 TLB state: cache data/control/status, bank masks, fault status/address, TMZ control, retry timeout status, reserved-space encoding status, CAM ECC control, and performance controls/results.
- SQ debug/indexed state: SQ local debug status/control, wave active/valid/mode/status/state, GPR/LDS/DVGPR allocation, instruction-buffer status, performance snapshot data and PC, exception/trap state, scratch base, hardware IDs, scheduler mode, XNACK state/mask, program counter, and TTMP registers.

The numeric values are offsets or indexed-register numbers, not complete CPU physical addresses. Consumers must combine them with the appropriate ASIC base-address mapping and access helper semantics.

## Dependencies

This chunk depends on generated AMD ASIC metadata for GC 12.1.0 and on the broader AMDGPU register-header convention.

Important dependency surfaces:

- The exact macro names are a compile-time API. In-tree users may reference these tokens directly or through generated helper macros.
- `reg*` macros rely on the paired `*_BASE_IDX` values and the address-block base definitions understood by AMDGPU register access code.
- `ixSQ_*` macros depend on indexed-register access paths rather than ordinary MMIO register access.
- Correct use often requires sibling generated headers, especially shift/mask headers for field positions and masks.
- Semantic access rules are not present here. Driver code or hardware documentation must provide whether a register is read-only status, writable control, write-one-to-clear, clear-on-read, indexed, per-instance, per-VMID, per-context, or fuse/topology dependent.
- Repeated GCVM context macros for contexts 0-15 depend on generated consistency. A wrong offset in one repeated context can compile cleanly while affecting only one VM context.

No local includes, preprocessor conditionals, type definitions, global variables, external library calls, or C functions are introduced by this line range.

## Risks and Edge Cases

- The chunk starts mid-block and mid-register pair: `regWGS_COMPUTE_PGM_LO` is above the requested range, while its `_BASE_IDX` is line 9898. A merged analysis must stitch this pair with the previous chunk.
- The chunk ends mid-`gfx_se_sqind`: `ixSQ_WAVE_TTMP13`, `ixSQ_WAVE_TTMP14`, `ixSQ_WAVE_TTMP15`, `ixSQ_WAVE_M0`, and `ixSQ_WAVE_EXEC_*` follow after line 12409, along with the include-guard close.
- Offset macros provide no type safety. Misusing an offset with the wrong access helper or base index can compile but read or write the wrong hardware register.
- Several blocks contain status, fault, interrupt, debug, control, and performance registers adjacent to each other. Treating status/fault registers like ordinary writable controls is a caller-side hazard not prevented by this header.
- VM, IOMMU, ATS, XGMI/GPUIOV, TMZ, translation-bypass, and fault-control offsets are correctness- and security-sensitive. Incorrect programming could affect memory isolation, address translation, page fault delivery, or virtualization behavior.
- WGS dispatch/program/scratch/user-data and trap/debug offsets are execution-sensitive. Incorrect writes could corrupt compute dispatch state or debugging/trap handling.
- Clock-gating, CAC, DIDT, and power-control offsets are power/performance sensitive and may require hardware-specific sequencing not visible in the generated macro list.
- Repeated performance counter and context register families have many near-identical names. Copy/paste mistakes in callers can compile while selecting the wrong counter, context, or subblock.
- The `reg..._BASE_IDX` values in this slice are mostly `1`; assuming that globally for the file would be wrong because earlier chunks contain base index `0` and later indexed blocks omit base indices.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the start of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`, including the address-block comment at line 9871, base address `0x31a00`, and the missing `regWGS_COMPUTE_PGM_LO` offset paired with the first visible `_BASE_IDX`.
- Earlier chunks contain the file header, include guard, SDMA and prior GC register blocks, and any global ordering assumptions before this WGS tail.
- Next chunk context is needed for the remainder of `gfx_se_sqind`, including later TTMP, `M0`, `EXEC`, and any following SQ indexed-register definitions.
- Companion GC 12.1.0 shift/mask headers are outside this chunk, so field layouts for the visible offsets cannot be derived here.
- Driver call sites are outside this chunk. Any claim about reset values, legal programming sequences, instance selection, polling requirements, or side effects must be confirmed against callers or hardware documentation.

## Summary

This chunk is a generated register-offset API surface for AMD GC 12.1.0. It exports WGS, shader-engine, power, performance, GCVM, UTCL2/ATC/L2TLB, PSP, and SQ indexed-register constants. The main integration contract is exact macro spelling and numeric accuracy; the main analysis risks are the boundary-split WGS and SQ blocks, dense repeated VM/performance register families, and the absence of access semantics in the offset header itself.


### chunk_b9455572a28d_0006 lines 12410-12418

# Chunk Research: chunk_b9455572a28d_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 12410-12418

## Scope

This chunk is the final part of the generated GC 12.1.0 register-offset header. It defines the last visible SQ wave indirect register selector constants and then closes the header guard:

- `ixSQ_WAVE_TTMP13` = `0x0279`
- `ixSQ_WAVE_TTMP14` = `0x027a`
- `ixSQ_WAVE_TTMP15` = `0x027b`
- `ixSQ_WAVE_M0` = `0x027d`
- `ixSQ_WAVE_EXEC_LO` = `0x027e`
- `ixSQ_WAVE_EXEC_HI` = `0x027f`
- `#endif` closes `_gc_12_1_0_OFFSET_HEADER`, opened near the top of the file.

## APIs And Data Exposed

The chunk exposes C preprocessor macros only. There are no functions, structs, enums, or inline helpers. The `ix*` naming marks these as indirect register indices used with SQ wave debug/inspection paths rather than MMIO register offsets paired with `_BASE_IDX` macros.

The public API surface is compile-time substitution: including `gc/gc_12_1_0_offset.h` makes these symbolic indices available to GC 12.1 driver code. Known direct consumers in this tree include `gfx_v12_1.c`, which passes `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, and `ixSQ_WAVE_M0` into `wave_read_ind()` while building type-4 wave debug data.

## Control Flow

This chunk has no runtime control flow. Its effect is during preprocessing and compilation:

1. Consumers include `gc/gc_12_1_0_offset.h`.
2. References to these `ixSQ_WAVE_*` names expand to numeric selector values.
3. Runtime code uses the expanded constants as indices for SQ indirect wave reads, typically through writes to `regSQ_IND_INDEX` followed by reads from `regSQ_IND_DATA`.
4. The final `#endif` terminates the file's include guard.

## State And Semantics

These macros describe hardware state locations inside a selected shader wave:

- `TTMP13` through `TTMP15` are trap temporary register slots in the wave state block. No direct amdgpu consumer was visible in the searched driver code for these three specific symbols, but they complete the contiguous `TTMP` register group begun in earlier lines.
- `M0` names the wave's `M0` register selector. In GC 12.1 usage, `gfx_v12_1_read_wave_data()` reads it into the debug wave-data buffer after instruction-buffer debug state.
- `EXEC_LO` and `EXEC_HI` name the low and high halves of the wave execution mask. `gfx_v12_1_read_wave_data()` records both halves as part of the wave snapshot.

The chunk does not allocate or mutate software state. It is authoritative metadata for hardware register indexing; correctness depends on matching the GC 12.1.0 hardware specification.

## Dependencies

Upstream dependencies visible from the chunk:

- The header guard `_gc_12_1_0_OFFSET_HEADER` must have been opened before this tail section.
- Earlier chunks define the surrounding `ixSQ_WAVE_*` constants, including `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP12` and other wave state selectors.
- Runtime consumers depend on SQ indirect access helpers and registers outside this chunk, including `wave_read_ind()`, `regSQ_IND_INDEX`, and `regSQ_IND_DATA`.

Downstream include dependencies visible in the tree:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`

## Risks

- Offset accuracy is critical. A wrong `ixSQ_WAVE_EXEC_*` or `ixSQ_WAVE_M0` value would silently read the wrong wave register and corrupt debug, trap, or diagnostic output.
- `ixSQ_WAVE_M0` is `0x027d` here, while several older GC headers in the tree use `0x027c`. Code must keep using the generation-specific included header instead of assuming a universal `M0` index across all GC generations.
- The `TTMP13`-`TTMP15` symbols have no visible direct amdgpu use in the searched code, so breakage could appear only through less common debug, firmware, generated-table, or out-of-tree consumers.
- Because the chunk closes the include guard, deleting or moving the final `#endif` would affect the entire header's parseability rather than only these last six macros.

## Unresolved Cross-Chunk References

- The complete `TTMP` sequence and surrounding SQ wave selector layout are defined in earlier chunks; this chunk only shows its final entries.
- The include guard opening and file-level generation context are outside the requested line range.
- `wave_read_ind()` and the SQ indirect register programming sequence are implemented in consumer source files, not in this header.
- The hardware source of truth for why GC 12.x places `M0` at `0x027d` rather than the older `0x027c` value is not visible in this chunk.

