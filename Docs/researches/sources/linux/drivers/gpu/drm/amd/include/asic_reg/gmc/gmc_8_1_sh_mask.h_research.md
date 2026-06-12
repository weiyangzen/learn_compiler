# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bf850400b614_0001: lines 1-5156
- chunk_3e3f863074fd_0002: lines 5157-9960
- chunk_29b2a4a09b72_0003: lines 9961-14961
- chunk_0fed73b66171_0004: lines 14962-15682

## Synthesized Findings

### chunk_bf850400b614_0001 lines 1-5156

# Chunk Research: chunk_bf850400b614_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`  
Line range: 1-5156

## Scope And Role

This chunk is the opening 5,156 lines of the generated-style AMDGPU GMC 8.1 register bitfield mask header. It starts the file banner and include guard, then defines `*_MASK` and `*__SHIFT` preprocessor constants for memory-controller, hub, VM, RPB, and XPB registers.

The chunk contains no functions, structs, enums, or storage definitions. Its role is to provide symbolic bitfield encodings used by GMC 8.1 register programming code after including the matching register-offset header, usually `gmc_8_1_d.h`.

Major register families covered here:

- `MC_CONFIG`, `MC_CG_CONFIG`, `MC_CONFIG_MCD`, and `MC_CG_CONFIG_MCD` write/read enable and indexed-access fields.
- `MC_ARB_*` arbitration, aging, ECC/GECC, replay, refresh, timing, GRUB, power-management, and performance fields.
- `MC_CITF_*` client-interface credits, return mode, watermarks, clock-gating, and local read/write client controls.
- `MC_HUB_*` read-request, write-data-path, write-return, client throttling, credits, busy/idle status, and per-client hub path controls.
- `MC_RPB_*` request path buffer ordering, queue, arbitration, write-combine, performance counter, and TCI controls.
- `MC_SHARED_*`, `MC_RD_GRP_*`, and `MC_WR_GRP_*` channel maps, remaps, virtualization reset/active function fields, blackout controls, and client group maps.
- `MC_VM_*` framebuffer/aperture registers, DC write hit regions, L1 TLB controls/status, and MB/MD TLB debug fields.
- `MC_XPB_*` crossbar/router source apertures, destination maps, client-location-group configs, P2P BARs, peer system BARs, interface status/configuration, pipe status, reset/stall controls, sticky status, and performance knobs.

The line range ends after `MC_XPB_CLG_CFG29__LB_TYPE__SHIFT`; the rest of `MC_XPB_CLG_CFG29` and subsequent XPB definitions continue outside this chunk.

## APIs And Macro Surface

The "API" exposed by this chunk is entirely macro-based. For each visible bitfield, the header provides a mask constant and a shift constant using the pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers combine these with register offsets and register access helpers, for example by clearing `FIELD_MASK` bits, shifting a value by `FIELD__SHIFT`, and ORing the masked result into a 32-bit register value. The constants are not typed; the C preprocessor substitutes integer literals such as `0xff`, `0x80000000`, or `0xffffffff`.

Representative macro groups:

- `MC_CONFIG__MCDW_WR_ENABLE_MASK` through `MC_CONFIG__MCC_INDEX_MODE_ENABLE__SHIFT` configure write lanes, read enable, and indexed access.
- `MC_ARB_GECC2_STATUS`, `MC_ARB_GECC2_MISC`, `MC_ARB_GECC2_DEBUG`, and `MC_ARB_GECC2_DEBUG2` expose ECC status, clear, replay, and injection/debug fields.
- `MC_ARB_RTT_*`, `MC_ARB_CAC_CNTL`, `MC_ARB_DRAM_TIMING*`, and `MC_ARB_RFSH_*` cover training, calibration, timing, and refresh controls.
- `MC_CITF_CREDITS_*`, `MC_CITF_INT_CREDITS*`, and `MC_CITF_RET_MODE` describe credit accounting and return ordering between the client interface and arbiter.
- `MC_HUB_RDREQ_*` and `MC_HUB_WDP_*` provide repeated per-client throttling fields such as `ENABLE`, `PRESCALE`, `BLACKOUT_EXEMPT`, `STALL_MODE`, `STALL_OVERRIDE`, `MAXBURST`, `LAZY_TIMER`, `STALL_OVERRIDE_WTM`, and optional bypass/VM-bypass/priority fields.
- `MC_VM_FB_LOCATION`, `MC_VM_AGP_*`, `MC_VM_SYSTEM_APERTURE_*`, `MC_VM_DC_WRITE_*`, and `MC_VM_MX_L1_TLB_CNTL` describe memory aperture and VM translation controls.
- `MC_XPB_RTR_SRC_APRTR*`, `MC_XPB_RTR_DEST_MAP*`, `MC_XPB_XDMA_RTR_*`, `MC_XPB_P2P_BAR*`, and `MC_XPB_PEER_SYS_BAR*` define routing and peer-to-peer address mapping fields.

This header is included by multiple AMDGPU/PowerPlay/display source files, including `gmc_v8_0.c`, `vi.c`, `dce_v10_0.c`, `sdma_v3_0.c`, several `*_smumgr.c` files, and BACO code. Actual register addresses and higher-level register access helpers are outside this file.

## Control Flow

There is no runtime control flow. The only compile-time structure visible in this chunk is the include guard:

- `#ifndef GMC_8_1_SH_MASK_H`
- `#define GMC_8_1_SH_MASK_H`

No conditional feature branches, generated loops, or inline helpers appear in this chunk. Runtime control flow is external: driver code chooses when to read, modify, and write hardware registers using these masks and shifts.

Important implied control patterns in consumers:

- Read-modify-write paths use a mask to preserve unrelated bits in a register.
- Field encoders must shift values by the paired `__SHIFT` before applying or comparing against the paired mask.
- Status and clear fields, especially ECC/status and sticky/W1C-style fields, require register-specific write semantics from the hardware documentation; this header only names bit positions.

## State And Mutability

This chunk defines no C objects and owns no runtime state. The state represented by the macros lives in GPU registers:

- Arbiter state includes read/write group aging, replay, refresh, busy, power, timing, ECC, and GRUB arbitration controls.
- CITF/hub state includes credits, stalls, outstanding transaction status, per-client limits, bypass controls, and idle/busy flags.
- VM state includes framebuffer and AGP apertures, default aperture address, TLB enable/invalidate/debug bits, and L2 credit fields.
- Shared state includes channel mapping/remapping, virtual-function enable/reset/active-function fields, blackout controls, and MCD enable/clock-gating setup.
- XPB state includes routing apertures, destination maps, peer BAR validity/address fields, P2P BAR controls, interface credits/status, pipe fullness, sticky status, and sub-block reset/stall bits.

Mutability is entirely through hardware register writes performed elsewhere. Some named fields indicate special write behavior, such as `*_CLEAR*` fields, `MC_XPB_STICKY_W1C__BITS`, invalidation bits in TLB debug registers, and reset/stall bits in `MC_XPB_SUB_CTRL`; this chunk does not encode those semantics beyond naming and bit placement.

## Dependencies

Direct dependencies are minimal because the file is pure preprocessor data:

- A C/C++ preprocessor capable of expanding `#define` constants.
- Include-order discipline so consumers include the correct GMC 8.1 mask header alongside matching GMC 8.1 register offset definitions.
- Hardware-specific register access code that knows which registers are valid for each ASIC and how read/write side effects behave.

Cross-file dependencies visible from include usage:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.c`, `vi.c`, `amdgpu_amdkfd_gfx_v8.c`, and `sdma_v3_0.c` include this header for VI/GMC v8 register programming.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/...` SMU manager and BACO files include it for power-state, reset, and memory-controller control sequences.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce112/dce112_compressor.c` and `amdgpu/dce_v10_0.c` include it for display/compression-related memory controller fields.
- The full header continues after this chunk and eventually closes the include guard; this chunk alone is not a complete standalone header.

## Risks And Maintenance Notes

These definitions are low-level hardware contracts. Incorrect masks, shifts, or register-family pairing can silently corrupt adjacent fields during read-modify-write sequences.

The macros are untyped integer literals. Consumers must be careful with `0x80000000` and `0xffffffff` values in signed arithmetic contexts, and should generally operate on unsigned 32-bit register values.

Many register layouts are highly repetitive across clients (`MCDW` through `MCDV`, `SDMA0/1`, `VCE0/1`, `UVD`, `HDP`, `ISP`, `VP8`, and others). Copy/paste mistakes in consumers are easy because similar fields sometimes differ subtly, such as optional `VM_BYPASS`, `URG_BYPASS_AVAIL_OVERRIDE`, `PRIORITY_DISABLE`, or different credit widths.

Reserved/debug/TBD fields are exposed as masks, for example `DEBUG_RSV`, `RSVD*`, `TBD_FIELD`, and generic `FIELDNAME*`. Production code should avoid writing arbitrary values to those fields unless the relevant ASIC documentation or existing programming sequence requires it.

Status and clear fields share registers in several places. For example, GECC status registers include both status and clear bitfields; sticky/W1C fields appear in XPB. Treating these like normal read-write configuration bits can clear errors or trigger side effects.

The chunk boundary is in the middle of a repeated XPB CLG definition. Research or tooling that only consumes lines 1-5156 will see `MC_XPB_CLG_CFG29` partially defined; complete parsing requires the next chunk.

## Unresolved Cross-Chunk References

The following visible definitions continue outside this chunk:

- `MC_XPB_CLG_CFG29` begins at lines 5153-5156 but still needs `P2P_BAR`, `HOST_FLUSH`, and `SIDE_FLUSH` mask/shift definitions from the next lines.
- The full sequence of `MC_XPB_CLG_CFG30`, `MC_XPB_CLG_CFG31`, extra read CLG configuration, and later XPB registers is outside this chunk.
- The include guard close (`#endif`) is outside this chunk.
- Any register offset definitions, ASIC-specific register programming sequences, and helper macros that consume these masks are outside this file and should be covered by the relevant source-file or header reports.


### chunk_3e3f863074fd_0002 lines 5157-9960

# Chunk Research: chunk_3e3f863074fd_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`
Line range: 5157-9960

## Scope

This chunk is a generated-style AMDGPU GMC 8.1 register bitfield header segment. It contains only preprocessor constants: 4804 `#define` lines covering 499 visible register-like macro groups. Each register field is exposed as a pair of macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.

The chunk begins in the middle of the `MC_XPB_CLG_CFG29` field set, continues through memory-crossbar, performance counter, ATC/VM, GMCON, and memory-sequencer/PHY-control masks, and ends in the middle of `MC_SEQ_WR_CTL_2_LP`. There is no include guard, function, type, or variable declaration visible in this range.

## APIs And Data Defined

The API surface is a flat C preprocessor namespace for extracting and composing bitfields in 32-bit hardware register values. Consumers pair these `_MASK` and `__SHIFT` macros with register offset macros from the paired GMC 8.1 offset header and the AMDGPU register-access helpers.

Major visible groups:

- `MC_XPB_*` fields at lines 5157-5244 cover XPB client-group configuration slots 29-36, read comparators/masks, write-combine buffer selection, load-balancer type, peer-to-peer BAR selection, and host/side flush selectors.
- `MC_XBAR_*` fields at lines 5245-5402 cover memory crossbar address decoding, remote request enables, read/write request and return credits, channel remap, arbitration priority/burst controls, FIFO monitor controls/results, and spare words.
- `*_PERFCOUNTER_*` fields at lines 5403-5884 cover low/high counter words, compare values, counter configuration, and result control for MC CITF, HUB, RPB, MCBVM, MCDVM, VM L2, MC_ARB, ATC, and CHUB_ATC blocks. Common config fields include `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`; common result-control fields include counter select, start/stop triggers, `ENABLE_ANY`, `CLEAR_ALL`, and stop-on-saturate.
- `ATC_*` fields at lines 5885-6338 cover ATS/ATC aperture configuration, ATS control/debug/status/fault reporting, ATC clock gating, L2 and L1 TLB/cache debug/status, VMID-to-PASID mapping for VMIDs 0-15, VMID outstanding status, SMU status, and L2 status extensions.
- `GMCON_*` fields at lines 6339-6510 cover RENG RAM indexing/data, RENG execute controls, stutter/deep-sleep/power-management controls, register-save ranges and exclusions, GMCON performance monitor control/results, PGFSM command read/write controls, busy/handshake masks, low-power target, and debug status.
- `VM_*` and `MC_VM_*` fields at lines 6511-7222 cover VM L2 cache configuration/invalidation/status, VM context 0/1 control and fault behavior, dummy-page faults, context page-table base/start/end fields, invalidate request/response bits for domains 0-15, PRT apertures, context disable bits, fault status/client/address/default address fields, VM bank selection, identity apertures, VF framebuffer size/offset registers, northbridge/MMIO and MARC mapping fields, and MB L1 TLS0 control/range/fault status.
- `MC_SEQ_*`, `MC_PMG_*`, `MC_IMP_*`, `MC_TRAIN_*`, and `MC_IO_*` fields at lines 7223-9634 cover the memory sequencer control/timing surface: DRAM mode controls, RAS/CAS/misc timing, power-management commands/configuration, impedance calibration, WCDR controls, training wakeup/capture/mask/clear registers, EDC thresholds/status, IO TX/RX controls for DPHY/APHY D0/D1 lanes, drive-strength controls, CDR controls, FIFO controls, TX/RX framing maps, pad controls, BIST control/data/result fields, sequencer perf counters/status, reserved fields, supervisor controls, and register/bit remap fields.
- Low-power timing mirror groups at lines 9819-9960 define `_LP` variants for RAS/CAS/misc timing, read controls, write controls, and the beginning of `MC_SEQ_WR_CTL_2_LP`.

## Control Flow

There is no executable control flow in this chunk. There are no functions, branches, loops, inline helpers, or preprocessor conditionals visible here.

Runtime control flow is indirect. Driver code reads or writes a GMC register, then uses these macros to isolate or assemble the relevant fields. A typical read path masks a register value and shifts it down; a typical write path shifts a field value up, masks it, and ORs it with other fields. The order-sensitive hardware flows are represented only as named fields:

- VM and ATC invalidation flow is represented by request/status fields such as `VM_L2_CNTL2__INVALIDATE_ALL_L1_TLBS`, `VM_L2_CNTL2__INVALIDATE_L2_CACHE`, `VM_INVALIDATE_REQUEST__INVALIDATE_DOMAIN_*`, `VM_INVALIDATE_RESPONSE__DOMAIN_INVALIDATED_*`, and `ATC_ATS_VMID_STATUS__VMID*_OUTSTANDING`.
- Fault handling flow is represented by context/fault fields such as VM protection fault enable/save/default bits, fault status fields, `ATC_ATS_FAULT_*`, and `MC_VM_MB_L1_TLS0_PROTECTION_FAULT_*`.
- Memory power/stutter/training flows are represented by fields in `GMCON_MISC*`, `GMCON_PGFSM_*`, `MC_PMG_*`, `MC_SEQ_TRAIN_*`, and `MC_IO_*`, but sequencing rules are outside this header.

## State And Data Effects

The chunk declares no storage and mutates no state by itself. The constants are hardware ABI data used to interpret or produce MMIO register values.

State affected by consumers includes:

- XPB/XBAR routing and credit state through peer-to-peer BAR, flush, remote request, channel remap, arbitration, and credit fields.
- Performance counter state through enable, clear, select, trigger, compare, and saturation fields across multiple GMC/ATC blocks.
- ATC and VM translation state through aperture, PASID mapping, TLB/cache invalidation, context enable/depth/block-size, page-table address, bank-select, PRT, identity aperture, and fault-default fields.
- Fault reporting state through protection-fault address/status/client fields, ATC ATS fault info/address/status fields, and MB L1 TLS0 fault fields.
- Power and memory-controller state through GMCON stutter/deep-sleep/PGFSM fields, PMG configuration, DRAM timing, impedance calibration, training wakeups, IO PHY TX/RX/CDR controls, pad controls, BIST fields, and sequencer supervisor/status fields.

Most masks fit within a 32-bit register word; full-width fields use `0xffffffff` masks. Repeated numbered fields use regular bit positions, such as VMID/domain status bits and byte/bit remap fields.

## Dependencies

- This header depends on the paired register-offset definitions for GMC 8.1, likely `gmc_8_1_offset.h`, to identify which register address a field belongs to. This chunk provides field positions only.
- Consumers depend on AMDGPU register helpers and bitfield conventions, such as read/write MMIO helpers plus idioms equivalent to `(value & FIELD_MASK) >> FIELD__SHIFT` and `(field << FIELD__SHIFT) & FIELD_MASK`.
- Macro naming must stay aligned with generated AMD ASIC register data and with other ASIC headers. Cross-ASIC code often relies on stable field names while including the header for the active GPU family.
- The semantic meaning, reset values, access permissions, write-one-to-clear behavior, and required hardware sequencing are not encoded here; those depend on hardware documentation and the driver code using these macros.

## Risks And Invariants

- The file is a global macro namespace. Renaming or duplicating a macro can break all consumers at compile time, while a wrong mask or shift can compile cleanly and silently access the wrong bits.
- The `_MASK` and `__SHIFT` pair for each field is an invariant. Consumers assume the mask and shift describe the same bit slice; mismatches would corrupt register programming.
- Generated repetition is intentional. Arrays such as VMID mappings, invalidation domains, training wakeup bits, TX/RX framing bytes, IO D0/D1 lane controls, BIST data words, and bit remap registers should not be manually deduplicated in this header.
- Several fields control high-risk hardware behavior: VM invalidation, page-table addressing, protection fault handling, stutter/deep-sleep, PGFSM power commands, memory timing, PHY training, and BIST. Wrong values can cause GPU hangs, stale translations, memory training failures, or unreliable fault reporting.
- Reserved fields are still exposed, for example `GMCON_MISC2_RESERVED*`, `PMVCAL_RESERVED`, and sequencer reserve fields. Driver code should avoid changing reserved bits unless the hardware programming guide requires it.
- Chunk boundaries split semantic register groups. The first visible group lacks the earlier `MC_XPB_CLG_CFG29` fields, and the final `MC_SEQ_WR_CTL_2_LP` register continues after line 9960.

## Unresolved Cross-Chunk References

- Lines before 5157 contain the beginning of the file and earlier GMC mask groups, including the start of `MC_XPB_CLG_CFG29` and likely the include guard/license context.
- Lines after 9960 continue `MC_SEQ_WR_CTL_2_LP` and the rest of the generated mask header, including the closing include guard.
- The paired offset header is needed to map each register field group to a hardware address.
- Runtime behavior and legal sequencing for VM invalidation, PASID updates, stutter/PGFSM operations, training wakeups, BIST, and PHY controls are determined by AMDGPU call sites and hardware documentation outside this chunk.
- Cross-ASIC compatibility cannot be resolved from this chunk alone; similarly named fields in adjacent GMC versions may differ in masks, shifts, or register availability.


### chunk_29b2a4a09b72_0003 lines 9961-14961

# Chunk Research: chunk_29b2a4a09b72_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`
Line range: 9961-14961

## Scope

This chunk covers the middle of the generated-style AMDGPU GMC 8.1 register bitfield mask header. The visible range contains 5001 preprocessor `#define` lines: 2501 `*_MASK` definitions and 2500 `*__SHIFT` definitions. There are no C types, functions, storage objects, includes, or conditional blocks in this slice.

The chunk is not aligned to semantic register boundaries. It begins inside `MC_SEQ_WR_CTL_2_LP`, after the D0 data/DQS high-delay fields at lines 9957-9960, and ends inside `MC_SEQ_DLL_STBY`, before the matching shift for `MSTRSTBY_VAL` and the remaining standby-delay fields at lines 14962 and later.

The dominant content is memory-controller sequencer, memory PLL, training state-machine, power-management, and IO debug bitfield data. These macros are intended to be combined with the paired register-address macros from `gmc_8_1_d.h`, for example `mmMPLL_CNTL_MODE`, `mmMC_SEQ_PMG_DVS_CMD`, `mmMC_SEQ_IO_DEBUG_INDEX`, and `ixMC_IO_DEBUG_UP_159`.

## APIs And Data Defined

This header exposes compile-time bitfield APIs. For each hardware register field, the header normally provides:

- `<REGISTER>__<FIELD>_MASK`: the raw bit mask to isolate or update the field in a 32-bit MMIO register value.
- `<REGISTER>__<FIELD>__SHIFT`: the low-bit position used to shift an unmasked value into or out of the field.

The visible register families are:

- Lines 9961-9970: trailing `MC_SEQ_WR_CTL_2_LP` low-power write-control fields for D0/D1 high-delay and `WCDR_EN`. The first two fields of this register are in the previous chunk.
- Lines 9971-10040: low-power memory power-management command/timing registers: `MC_SEQ_PMG_CMD_EMRS_LP`, `MC_SEQ_PMG_CMD_MRS_LP`, `MC_SEQ_PMG_CMD_MRS1_LP`, `MC_SEQ_PMG_CMD_MRS2_LP`, and `MC_SEQ_PMG_TIMING_LP`. These define DRAM command address, mode operation, bank, end, chip-select, high address bits, and CKE/self-refresh timing fields.
- Lines 10041-10060: IO readback registers `MC_SEQ_IO_RWORD0` through `MC_SEQ_IO_RWORD7`, `MC_SEQ_IO_RDBI`, and `MC_SEQ_IO_REDC`, each represented as full-width 32-bit data/mask/EDC fields.
- Lines 10061-10200: sequencer training and test state machine control. `MC_SEQ_TCG_CNTL` controls reset, channel enable, start, FIFO load, command issue, refresh behavior, DBI, and done status. `MC_SEQ_TSM_CTRL` and related `MC_SEQ_TSM_*` registers describe state-machine actions, tests, counters, flags, update behavior, EDC/DBI/WCDR capture words, and miscellaneous WCDR/channel offsets.
- Lines 10201-10208: sequencer timer and DRAM error insertion fields.
- Lines 10209-10272: PHY timing fields for D0/D1 plus `MC_PHY_TIMING_2`, including RX/TX clock delay/extension/inversion/force controls, clock enables, write delay, and forced receive data power-on bits.
- Lines 10273-10566: memory PLL and MCLK control/status fields. This includes `MC_SEQ_MPLL_OVERRIDE`, `MCLK_PWRMGT_CNTL`, `DLL_CNTL`, microcode registers `MPLL_SEQ_UCODE_1/2`, `MPLL_CNTL_MODE`, function controls, spread-spectrum registers, `MPLL_CONTROL`, and AD/DQ PLL status registers.
- Lines 10567-10656: power-gating hardware/software control for the memory sequencer: `MC_SEQ_PMG_PG_HWCNTL`, `MC_SEQ_PMG_PG_SWCNTL_0`, and `MC_SEQ_PMG_PG_SWCNTL_1`.
- Lines 10657-10766: sequencer TSM debug index/data and decoded debug counters/status words: `MC_TSM_DEBUG_*`.
- Lines 10677-12050: indexed IO debug window fields. `MC_SEQ_IO_DEBUG_INDEX` and `MC_SEQ_IO_DEBUG_DATA` provide the access window, while `MC_IO_DEBUG_UP_0` through `MC_IO_DEBUG_UP_159` define four 8-bit `VALUE0`-`VALUE3` lanes per indexed debug register.
- Lines 12051-14818: extensive per-lane/per-channel IO debug field groups. These cover DQB0-DQB3 low/high byte lanes, DBI, EDC, WCK, CK, ADDRL, ADDRH, ACMD, CMD, DQ0/DQ1, and WCDR debug views. The repeated field shape is usually four byte-wide `VALUE0`-`VALUE3` masks/shifts over bits 0-31.
- Lines 14819-14846: `MC_SEQ_CNTL_3` pipe delay, replay clock-gating, force-pattern, IDSC, and CAC fields.
- Lines 14847-14886: GDDR5 power-down/exit controls and command words: `MC_SEQ_G5PDX_CTRL`, `MC_SEQ_G5PDX_CTRL_LP`, `MC_SEQ_G5PDX_CMD0`, `MC_SEQ_G5PDX_CMD0_LP`, `MC_SEQ_G5PDX_CMD1`, and `MC_SEQ_G5PDX_CMD1_LP`.
- Lines 14887-14916: sequencer sideband/special-register read/status and PHY-register broadcast controls. `MC_SEQ_PHYREG_BCAST` exposes channel enables plus lane-class mask bits for CKE, DQ, DBI, EDC, WCK, WCDR, CLK, CMD, and ADR.
- Lines 14917-14952: dynamic-voltage-scaling controls and command words: `MC_SEQ_PMG_DVS_CTL`, `MC_SEQ_PMG_DVS_CTL_LP`, `MC_SEQ_PMG_DVS_CMD`, and `MC_SEQ_PMG_DVS_CMD_LP`.
- Lines 14953-14961: the opening fields of `MC_SEQ_DLL_STBY`: enable, VCTRL ADC force/value, master-standby force, and the mask for master-standby value. The shift and remaining delay fields continue after the chunk.

## Control Flow

There is no executable control flow in this chunk. The preprocessor also has no local branching here; it is a flat sequence of macro definitions inside the file-level include guard that starts before this range.

Runtime control flow is indirect. Driver code reads a 32-bit register, applies a visible `*_MASK` and `*__SHIFT`, then writes the modified value through AMDGPU register helpers or command tables. The chunk itself does not encode access permissions, ordering constraints, polling rules, or reset sequencing.

Visible examples from this tree show how these macros participate in runtime paths:

- BACO/power-management command tables in `ci_baco.c`, `tonga_baco.c`, and `polaris_baco.c` use `MPLL_CNTL_MODE__MPLL_SW_DIR_CONTROL_MASK`, `MPLL_CNTL_MODE__MPLL_MCLK_SEL_MASK`, and `MPLL_CNTL_MODE__GLOBAL_MPLL_RESET_MASK` with their shifts to switch or reset the memory PLL.
- SMU manager code maps normal sequencer registers to low-power variants such as `mmMC_SEQ_PMG_DVS_CMD_LP`, `mmMC_SEQ_PMG_DVS_CTL_LP`, `mmMC_SEQ_G5PDX_CMD0_LP`, and `mmMC_SEQ_DLL_STBY_LP`; the masks in this chunk define field layout for those copied values.
- `gmc_v8_0.c` writes `mmMC_SEQ_IO_DEBUG_INDEX` with `ixMC_IO_DEBUG_UP_159` and reads `mmMC_SEQ_IO_DEBUG_DATA`; this chunk defines the indexed debug data field layout for `MC_IO_DEBUG_UP_159`.

## State And Data Effects

The chunk declares no storage and mutates no state by itself. Its state impact comes from consumers using the constants to access hardware registers.

The represented hardware state includes:

- DRAM sequencer low-power command programming for mode-register commands, EMRS/MRS command fields, power-management timing, DVS command/control, and G5 power-down/exit command words.
- Training/test state machine state for TCG/TSM start, done/error bits, debug counters, action/test encodings, EDC/DBI/WCDR captures, and debug index/data windows.
- PHY and IO training/debug state for clock/data delay, clock enable, RX/TX phase, offset calibration, VREF calibration, equalization, dynamic power management, TX boost pull-up/pull-down, WCDR phase/clock/select/capture, and per-channel debug bytes.
- Memory PLL and clocking state for MCLK power management, DLL timing/ready/reset, MPLL microcode, MPLL mode/function/spread-spectrum/control, and per-PLL status.
- Broadcast and sideband register access state through `MC_SEQ_PHYREG_BCAST`, `MC_SEQ_SREG_READ`, and `MC_SEQ_SREG_STATUS`.

Because these are masks and shifts, the invariant is that a consumer must mask before shifting on reads and shift before masking/ORing on writes. Full-width fields with mask `0xffffffff` and shift `0x0` represent whole-register payloads; byte-lane debug fields typically partition the register into four 8-bit values.

## Dependencies

- The paired address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h`. It supplies `mm...` and `ix...` register identifiers, while this file supplies bitfield layout.
- Direct include sites for `gmc_8_1_sh_mask.h` include AMDGPU GMC/display/KFD paths and powerplay SMU/HWMGR paths, including `amdgpu/gmc_v8_0.c`, `amdgpu/vi.c`, `amdgpu/dce_v10_0.c`, `amdgpu/sdma_v3_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v8.c`, `display/dc/dce112/dce112_compressor.c`, and several `pm/powerplay` BACO/SMU files.
- Runtime register access depends on AMDGPU/cgs helpers and command-table interpreters such as `RREG32`, `WREG32`, `cgs_read_register`, `cgs_write_register`, and BACO `CMD_READMODIFYWRITE` entries.
- Cross-ASIC consistency matters. Adjacent generations such as `gmc_7_1_sh_mask.h` define many of the same register/field names, sometimes with changed field availability or literal formatting. Shared power-management code relies on matching macro names for the selected ASIC header.
- Hardware meaning is external to this chunk. The header provides numeric bit layout but not the legal value ranges beyond bit width, side effects, reset values, read/write permissions, or sequencing requirements.

## Risks And Invariants

- This is hardware ABI data. A wrong mask or shift can target the wrong field inside a memory-controller register, causing incorrect DRAM training, PLL switching, power-state transitions, or debug reads.
- The file is a global macro namespace. Including multiple incompatible GMC generation mask headers in one compilation unit can collide on common names such as `MPLL_CNTL_MODE__MPLL_SW_DIR_CONTROL_MASK`.
- Several definitions intentionally use repeated names with `MASK_MASK`, such as `MC_SEQ_TCG_CNTL__VPTR_MASK_MASK` and `MC_SEQ_PHYREG_BCAST__DQ_MASK_MASK`. These are not typos in this chunk; the field name itself ends in `MASK`, and the generator appends `_MASK` for the macro kind.
- The indexed IO debug region is highly regular. `MC_IO_DEBUG_UP_0` through `MC_IO_DEBUG_UP_159` and most lane debug groups use four byte fields at shifts 0, 8, 16, and 24. Any skipped index or changed shift would silently decode debug data incorrectly.
- Many low-power registers mirror normal-power registers by name with `_LP`. SMU manager code copies normal registers to low-power registers. Divergence between corresponding normal and `_LP` field layouts must be deliberate.
- Some fields are status bits, some are write controls, and some are full 32-bit payloads. This header does not distinguish read-only, write-one-to-clear, self-clearing, or command-trigger fields.
- The chunk boundaries split two registers. A naive per-chunk consumer would see `MC_SEQ_WR_CTL_2_LP` missing its D0 data/DQS first fields and `MC_SEQ_DLL_STBY` missing the `MSTRSTBY_VAL__SHIFT` and remaining standby timing fields.
- Manual reformatting has compile-time risk even if numeric values do not change, because downstream code references exact macro names.

## Unresolved Cross-Chunk References

- `MC_SEQ_WR_CTL_2_LP` starts before this range. Lines 9957-9960 define `DAT_DLY_H_D0` and `DQS_DLY_H_D0`, which are needed to describe the complete register.
- `MC_SEQ_DLL_STBY` continues after this range. Line 14962 supplies `MC_SEQ_DLL_STBY__MSTRSTBY_VAL__SHIFT`, and later lines define entry/standby/CKE/exit delay fields plus the `_LP` variant.
- The file-level license, include guard start, earlier memory-controller field families, and final `#endif` are outside this chunk.
- Address constants for every visible register are unresolved here and must be merged from `gmc_8_1_d.h` or adjacent research for that file.
- Runtime behavior for training, PLL switching, BACO, DVS, and debug probing is only visible through external consumers. This chunk documents the bitfield vocabulary but not the full procedures that use it.


### chunk_0fed73b66171_0004 lines 14962-15682

# Chunk Research: chunk_0fed73b66171_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`
Line range: 14962-15682

## Scope

This chunk is the final slice of the generated AMD GMC 8.1 register field mask/shift header. It contains C preprocessor constants only: `#define` values for bit masks and bit shifts used to pack, unpack, or update fields in memory-controller, arbitration, and MCIF writeback registers. It ends with the closing `#endif /* GMC_8_1_SH_MASK_H */`, so this range closes the full header.

The chunk starts in the middle of the `MC_SEQ_DLL_STBY` register definition. The matching mask for `MC_SEQ_DLL_STBY__MSTRSTBY_VAL` is on line 14961, immediately before the requested range; line 14962 contains only that field's `__SHIFT`. Within the requested range there are 719 `#define` directives: 359 visible `*_MASK` definitions and 360 visible `__SHIFT` definitions. The one extra shift is caused by the range boundary.

## APIs And Data Defined

- The public API surface is a large set of generated macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Mask macros define the bit lane occupied by a hardware field in a 32-bit MMIO register value.
- Shift macros define the least-significant bit position for that same field.
- These are field-definition constants, not register offsets. The matching `gmc_8_1_d.h` offset header and register-access helpers are needed before software can read or write the actual hardware locations.

Major register families visible in this range:

- `MC_SEQ_DLL_STBY` and `MC_SEQ_DLL_STBY_LP`: DLL standby and low-power standby controls, including enable, forced VCTRLADC/master-standby values, entry/standby/exit delays, and TCKE extension fields.
- `MC_DLB_*`: memory-controller DLB/data-loopback style configuration, PRBS run/error controls, sweep/FIFO reset controls, write masks, sticky error/lock/sweep status, and eight miscellaneous 32-bit status data registers.
- `MC_ARB_HARSH_*`: read/write arbitration controls for harsh scheduling. These include priority-enable masks, high/low threshold groups, bandwidth-period groups, bandwidth-count groups, saturation groups, and read/write control bits such as force-highest, round-robin mode, bank-age-only, legacy mode, catchup, stall forcing, and performance-monitor selection.
- `MC_ARB_GRUB_PRIORITY*`: read and write GRUB priority fields for clients such as CB, DB, TC, ACPG, ACPO, DMIF, MCIF, RLC, VMC, SDMA, SMU, VCE, UVD, XDMA/XDMAM, HDP, UMC, SEM, IH, VP8, ISP, VIN0, and reserved slots.
- `MCIF_WB_*`: MCIF writeback buffer manager controls, status, pitch, per-buffer status for buffers 1-4, arbitration and urgency-watermark controls, test-debug index/data, luma/chroma buffer addresses and offsets, VCE-side buffer-manager controls, and HV/default/allowed VMID controls.

## Control Flow

There is no runtime control flow in this chunk. It is data-only preprocessor content.

The typical consuming flow is indirect:

1. A GMC 8.1, DCE, power-management, SDMA, UVD, or KFD implementation includes `gmc_8_1_sh_mask.h` together with `gmc_8_1_d.h`.
2. Code reads a register through MMIO helpers or prepares a write value.
3. Field helper macros use the `*_MASK` and `__SHIFT` constants to isolate, clear, encode, or decode a field.
4. The resulting value is written back to the register or interpreted as hardware status.

Because this is a mask header, it influences control flow only through later register access decisions. For example, status masks can decide whether a buffer is active or locked, and control masks can decide which writeback, arbitration, loopback, or standby fields are modified.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used by C expressions that manipulate 32-bit register values.
- Hardware state affected by consumers includes memory-controller standby timing, data-loopback and PRBS test state, FIFO/reset/sweep state, memory arbitration priorities and throttling, MCIF writeback buffer ownership/status/addressing, writeback interrupts, line counters, overflow/error flags, and VMID permission/default state.
- Most fields appear as mask/shift pairs. Full-register fields use `0xffffffff` masks with shift `0`, for example several `DATA`, address, and PRBS error-limit fields.
- Per-buffer MCIF writeback status fields repeat for buffers 1-4 with identical bit layout: active, SW/VCE locked, overflow, disable, mode, buffer tag, next buffer, field, current line, long/short line errors, frame-length error, plus secondary current-line/new-content/color-depth status.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h`; this chunk only defines field positions.
- Known direct includers of `gmc_8_1_sh_mask.h` include `amdgpu/gmc_v8_0.c`, `amdgpu/dce_v10_0.c`, `amdgpu/sdma_v3_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v8.c`, `amdgpu/vi.c`, display compressor code, and several PowerPlay BACO/SMU managers.
- MCIF writeback field names are mirrored in other ASIC-generation headers and are consumed by display writeback infrastructure through register/field table macros in files such as `display/dc/dcn10/dcn10_dwb.h`, although newer DCN headers often use instance-prefixed variants.
- Register access depends on AMDGPU/DC MMIO helpers and token-pasting field macros that expect the exact generated names and suffix conventions.
- Hardware semantics are external to this generated file. The source database or register specification that produced these masks is not present in this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed mask or shift can silently encode a field into the wrong bits while preserving compilation.
- The chunk starts mid-pair: `MC_SEQ_DLL_STBY__MSTRSTBY_VAL__SHIFT` lacks its matching mask inside the requested range because `MC_SEQ_DLL_STBY__MSTRSTBY_VAL_MASK` is on line 14961.
- Mask/shift pairs must remain consistent. For a contiguous field, the shift should match the low bit of the mask; generated validators should account for full-register masks, reserved/client-specific fields, and the boundary exception above.
- Names are part of the API. Token-pasting users depend on exact register names, field names, `_MASK`, and `__SHIFT` suffixes.
- Several groups are highly repetitive across read/write halves, buffers, and client groups. Copying a field from the wrong half or instance can compile but update an unrelated client, buffer, or arbitration lane.
- MCIF writeback address fields are full 32-bit addresses, while offset fields are narrower `0x3ffff` values. Treating offsets as full addresses, or vice versa, would corrupt writeback programming.
- Interrupt acknowledge and enable fields share nearby bits in the buffer-manager control registers. Consumers must distinguish status, enable, and ack semantics rather than treating similarly named fields as interchangeable.
- `MCIF_WB_HVVMID_CONTROL__MCIF_WB_ALLOWED_VMID_MASK_MASK` has a doubled `MASK` token in the generated macro name. This appears intentional from the field name `MCIF_WB_ALLOWED_VMID_MASK`; cleanup scripts must not collapse it to a different symbol.

## Unresolved Cross-Chunk References

- The opening license, include guard, and most earlier GMC 8.1 field definitions are outside this chunk.
- The missing `MC_SEQ_DLL_STBY__MSTRSTBY_VAL_MASK` partner for the first line is in the previous chunk at line 14961.
- Register offsets and base addresses for all visible fields require `gmc_8_1_d.h` and the calling driver's register access macros.
- Runtime behavior is implemented outside this header in AMDGPU GMC/DCE/SDMA/UVD/KFD and PowerPlay code; this chunk only supplies field constants.
- The authoritative generator input or hardware register database is not visible here, so the reason for exact field widths, reserved positions, and client ordering remains external.

