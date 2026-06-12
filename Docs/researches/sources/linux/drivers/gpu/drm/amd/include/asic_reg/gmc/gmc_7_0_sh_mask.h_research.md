# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f92556b885ea_0001: lines 1-5144
- chunk_0d98eb6a5e18_0002: lines 5145-6116

## Synthesized Findings

### chunk_f92556b885ea_0001 lines 1-5144

# Chunk Research: chunk_f92556b885ea_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h`
Line range: 1-5144

## Scope

This chunk is the opening slice of the generated GMC 7.0 register shift/mask header. It contains the AMD MIT-style license, opens the `GMC_7_0_SH_MASK_H` include guard, and defines preprocessor constants for bitfield masks and shifts within GMC 7.0 registers.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible register-field groups cover memory-controller configuration and arbitration, ECC/fatal-error handling, DRAM timing, CITF and hub credit/weight controls, read/write request and data-path clients, RPB, VM aperture and TLB controls, XPB peer/P2P routing, XBAR credits/performance monitors, many GMC performance counters, ATC/ATS/L1/L2/PASID fields, and the start of GMCON register-engine/stutter-control fields.

The chunk ends in the middle of `GMCON_MISC`: `GMCON_MISC__STCTRL_DISABLE_GMC_OFFLINE_*` is visible at lines 5143-5144, while later `GMCON_MISC` fields and `GMCON_MISC2` begin immediately after the requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `_MASK` constants encode the raw bit mask for a field in a 32-bit register value, for example `MC_CONFIG__MCDW_WR_ENABLE_MASK 0x1`, `MC_ARB_GECC2_STATUS__UNCORR_STS0_MASK 0x2`, and `ATC_VMID15_PASID_MAPPING__VALID_MASK 0x80000000`.
- `__SHIFT` constants encode the least-significant-bit position for the same field, for example `MC_CONFIG__MCDW_WR_ENABLE__SHIFT 0x0`, `MC_ARB_GECC2_STATUS__UNCORR_STS0__SHIFT 0x1`, and `ATC_VMID15_PASID_MAPPING__VALID__SHIFT 0x1f`.
- Lines 1-5144 contain 5,119 `#define` directives: one include-guard macro, 2,559 visible `_MASK` macros, and 2,559 visible `__SHIFT` macros. The requested range has complete mask/shift pairing for every visible field in the range.
- Address/register-number constants are not defined here. They are supplied by the companion `gmc_7_0_d.h` header with `mm<REGISTER>` names such as `mmMC_CONFIG` and `mmMC_ARB_RAMCFG`.

Major visible register families include:

- MC configuration and arbitration: `MC_CONFIG`, `MC_CONFIG_MCD`, `MC_CG_CONFIG`, `MC_ARB_*`, DRAM timing, refresh, power-management, bank/rank/row configuration, write/read throttling, latency tracking, and busy-status fields.
- ECC and fatal-error controls: `MC_ARB_FED_CNTL`, `MC_ARB_GECC2_STATUS`, `MC_ARB_GECC2_MISC`, `MC_ARB_GECC2_DEBUG`, `MC_ARB_GECC2_DEBUG2`, `MC_ARB_GECC2`, and `MC_ARB_GECC2_CLI`.
- CITF and hub request/return paths: `MC_CITF_*`, `MC_HUB_MISC_*`, `MC_HUB_RDREQ_*`, `MC_HUB_WDP_*`, `MC_HUB_WRRET_*`, client-specific credit/weight/priority fields for MCDW/MCDX/MCDY/MCDZ, CP, SDMA, HDP, UVD, VCE, SMU, RLC, MCIF, XDMAM, SAM, CPC/CPF, and related units.
- Read/write grouping and RPB: `MC_RD_*`, `MC_WR_*`, `MC_RPB_*`, group weights, CID queue controls, interface controls, arbitration, switch/combine controls, and RPB performance counter fields.
- VM and TLB controls: `MC_VM_FB_LOCATION`, `MC_VM_AGP_*`, system aperture fields, DC write hit regions, `MC_VM_MX_L1_TLB_CNTL`, `MC_VM_MB_*`, `MC_VM_MD_*`, L1 TLB debug/status fields, and L2 arbiter credit fields.
- XPB and XBAR routing: `MC_XPB_*` source apertures, destination maps, CLG config blocks, P2P BARs, peer system BARs, XDMA routing, sticky status, pipe/sub-control fields, and `MC_XBAR_*` address decode, credits, channel remap, arbitration, and perf monitor fields.
- Performance monitors: repeated `*_PERFCOUNTER_LO`, `*_PERFCOUNTER_HI`, `*_PERFCOUNTERn_CFG`, and `*_PERFCOUNTER_RSLT_CNTL` groups for CITF, HUB, RPB, MCBVM, MCDVM, VM L2, ARB, ATC, and CHUB ATC.
- ATC and ATS: VM aperture controls, ATS control/debug/fault/status/default-page fields, ATC clock-gating fields, L2/L1 TLB controls and debug/status fields, PASID mapping update status, and per-VMID PASID mapping fields for VMID0 through VMID15.
- GMCON start: register-engine RAM index/data and execute fields, plus the first visible `GMCON_MISC` register-engine and stutter-control fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through C preprocessor expansion by driver code that reads, writes, or updates MMIO register fields.

The typical consuming flow is:

1. A GMC/GFX7 consumer includes `gmc_7_0_d.h` for `mm<REGISTER>` address constants and `gmc_7_0_sh_mask.h` for `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
2. Code reads or constructs a 32-bit register value with helpers such as `RREG32`, `WREG32`, `REG_GET_FIELD`, or `REG_SET_FIELD`.
3. Field update helpers paste the register and field names into the mask/shift macros from this header.
4. The final value is written back to hardware or decoded into driver state.

This chunk therefore affects control flow indirectly. Incorrect masks or shifts can make later branches and hardware programming decisions operate on the wrong bits while the C code still compiles.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to encode and decode GMC hardware register state.
- Hardware state reached through consumers includes memory-controller arbitration, DRAM timing, return credits, hub request routing, VM apertures and TLBs, ATC/ATS translation state, PASID validity, performance-monitor selection, crossbar/XPB routing, ECC handling, and GMC stutter/register-engine behavior.
- Driver software state can also be derived from these fields. For example, `gfx_v7_0.c` reads `mmMC_ARB_RAMCFG` and decodes fields such as `MC_ARB_RAMCFG__NOOFBANK` and `MC_ARB_RAMCFG__NOOFRANKS` into `adev->gfx.config`.
- The naming convention is part of the API. Generic AMD register helpers depend on exact `REGISTER, FIELD` token names to expand to `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.c` directly includes this header together with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_d.h`.
- `gmc_7_0_d.h` supplies the companion register address macros. This chunk only supplies field layout, not register addresses.
- AMD GPU register helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD` depend on the `REGISTER__FIELD_MASK`/`REGISTER__FIELD__SHIFT` naming contract.
- Low-level MMIO helpers such as `RREG32` and `WREG32` provide the runtime register access that uses these constants after address constants from `_d.h` are selected.
- Neighbor generated headers such as `gmc_7_1_sh_mask.h`, `gmc_8_1_sh_mask.h`, and `gmc_8_2_sh_mask.h` expose related ASIC-generation field contracts, but this header is the specific GMC 7.0 bitfield contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a mask or shift silently changes hardware bit interpretation and can corrupt register programming while preserving compilation.
- Every visible field in this range has a `_MASK` and matching `__SHIFT`; validators should preserve this pairing.
- Some masks intentionally cover reserved or debug fields, such as `RSVD*` and `DEBUG_RSV`. These should not be removed just because normal driver code may not use them.
- Repeated register families are intentionally regular. Examples include VMID0-15 PASID mappings, per-client hub request/data-path controls, performance counter blocks, XPB CLG configs, P2P BARs, and router destination maps. Copy/paste or generation drift in one instance can target the wrong VMID, client, route, or counter while looking locally plausible.
- Field width must be inferred from masks, not from shift names. For example, `ATC_VMIDn_PASID_MAPPING__PASID_MASK` is a 16-bit field at shift 0, while `VALID` is a single high bit at shift 31.
- The include guard opens in this chunk and closes at the end of the full file, outside the requested range. Lines 1-5144 are not a standalone complete header.
- Manual edits are high risk because the file is generated hardware documentation. Regeneration from the authoritative register database is safer than hand-editing except for documented downstream fixes.

## Unresolved Cross-Chunk References

- The remainder of `gmc_7_0_sh_mask.h` after line 5144 contains the rest of `GMCON_MISC`, `GMCON_MISC2`, further GMCON stutter-control save-range fields, additional register masks/shifts, and the closing `#endif`.
- Absolute MMIO addresses require `gmc_7_0_d.h`; this chunk cannot resolve register offsets by itself.
- Runtime behavior is implemented outside this header, primarily in GFX/GMC/VM initialization, memory-configuration, performance-counter, and power-management paths that consume these macros.
- Field meanings beyond their symbolic names require the external hardware register database or generated documentation source; this chunk only preserves names, masks, and shifts.
- Cross-generation compatibility with `gmc_7_1_sh_mask.h` or later GMC headers cannot be inferred solely from this chunk, even when field names and values appear similar.


### chunk_0d98eb6a5e18_0002 lines 5145-6116

# Chunk Research: chunk_0d98eb6a5e18_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h`
Line range: 5145-6116

## Scope

This chunk is the tail of a generated AMD GMC 7.0 register mask/shift header. It contains only preprocessor constants, not executable C functions. The public API surface is a collection of `#define` names that consumers combine with register addresses from `gmc_7_0_d.h` and register access helpers such as `RREG32`/`WREG32`.

The final line of the chunk closes the header guard with `#endif /* GMC_7_0_SH_MASK_H */`, so this range includes the file terminator as well as the last macro groups.

## APIs And Macro Surface

The macros follow the pattern:

- `<REGISTER>__<FIELD>_MASK`: bit mask for a hardware register field.
- `<REGISTER>__<FIELD>__SHIFT`: shift amount for packing or extracting the field value.

Major register families in this chunk:

- `GMCON_*`: memory-controller control, stutter/self-refresh control, register-save ranges, performance monitor, PGFSM access, busy masks, and debug bits.
- `VM_*`: virtual-memory L2 cache controls, VM context controls, dummy-page fault controls, invalidation request/response bits, PRT apertures, protection fault reporting, page-table base/start/end addresses, VM debug, L2 clock-gating, bank-select, and identity aperture fields.
- `MC_ARB_HARSH_*`: memory-controller arbitration policy fields for read/write priority groups, bandwidth periods, counters, saturation, and harsh arbitration control.
- `MC_FUS_*`: fusion DRAM chip-select/base/limit/mode/aperture fields and fusion garlic bus arbitration, isochronous priority, response FIFO, outstanding limits, and per-client write priority fields.
- `MC_CG_DATAPORT`: a full 32-bit data field.
- `CHUB_ATC_L1_*`: ATC L1 TLB debug/status controls, including invalidate-all, credit sizing, deadlock detection, and bad ATS status.

Most address-like fields use 28-bit masks (`0xfffffff`) for physical/logical page numbers. Many group tables pack four 8-bit group fields per register at shifts `0x0`, `0x8`, `0x10`, and `0x18`.

## Control Flow

There is no runtime control flow in this chunk. The "flow" is declarative and ordered by hardware block/register family:

1. The range begins mid-`GMCON_MISC`, continuing fields that started before line 5145.
2. It proceeds through `GMCON_MISC2`, stutter/register-save/perf-monitor/PGFSM/debug controls.
3. It defines VM L2 and VM context/fault/invalidation/page-table fields.
4. It defines MC arbitration and fusion DRAM/garlic arbitration fields.
5. It ends with CHUB ATC L1 debug/status fields and the header guard terminator.

Runtime effects occur only when another C file uses these constants to set or clear bits in MMIO registers.

## State Modeled By This Chunk

The macros model hardware state rather than driver-owned software state:

- `GMCON_MISC`, `GMCON_MISC2`, `GMCON_MISC3`, and `GMCON_MASK` encode stutter/self-refresh behavior, memory power override, idle thresholds, PGFSM command forcing, and client busy masks.
- `GMCON_STCTRL_REGISTER_SAVE_RANGE*` and `GMCON_STCTRL_REGISTER_SAVE_EXCL_SET*` describe register address ranges and exclusions used by stutter/register-save hardware.
- `GMCON_PERF_MON_*` exposes start/stop thresholds, trigger selectors, monitored counter IDs, and 32-bit result counters.
- `GMCON_PGFSM_*` models PGFSM indirect access: FSM address, power up/down requests, P1/P2 select, read/write controls, SRBM override, register address select, write value, read value, selected PGFSM, and SERDES-master busy status.
- `VM_L2_CNTL*` and `VM_L2_STATUS` control VM L2 cache enablement, fragment processing, endian swap modes, cache update behavior, invalidation modes, effective sizes, force-miss bits, and busy status.
- `VM_CONTEXT0_CNTL` and `VM_CONTEXT1_CNTL` control context enablement, page-table depth/block size, and per-fault behavior for range, dummy page, PDE0, valid, read, write, and privileged faults. The fields distinguish interrupt/default/save behavior.
- `VM_CONTEXT*_CNTL2`, `VM_INVALIDATE_*`, and `VM_CONTEXTS_DISABLE` control status clearing, invalidate-on-clear behavior, subsequent fault updates, wait-for-idle on invalidate, per-domain invalidation requests/responses, and explicit context disabling.
- `VM_CONTEXT*_PROTECTION_FAULT_*`, `VM_FAULT_CLIENT_ID`, and default fault address fields describe captured fault status, client IDs, read/write direction, VMID, fault page address, and fallback physical page address.
- `MC_ARB_HARSH_*` state describes read/write arbitration tuning across groups 0-7, including priority enable groups, thresholds, bandwidth periods, bandwidth counters, saturation levels, round-robin/legacy modes, force-stall masks, and performance monitor select.
- `MC_FUS_DRAM*` fields describe chip-select enablement, split base address pieces, DIMM mapping, bank swizzle/swap, DCT selection/interleave/base/offset, limits, high address offsets, DRAM hole/GDDR5 mode, aperture base/top/default, C6-save aperture, and register lock.
- `MC_FUS_ARB_GARLIC_*` fields describe isochronous read enablement for DMIF/UVD/VCE/MCIF/UMC/VCEU/ACP, priority/tokurg overrides, request credits, response FIFO init values, 64-byte write enable, EDC response enable, outstanding response limits, and write priorities for CB/DB/TC/CP/HDP/XDP/UMC/UVD/RLC/IH/SDMA/SEM/SH/MCIF/VCE/VCEU/SMU/SAM/ACP.
- `CHUB_ATC_L1_*` fields describe L1 TLB debug controls, cache-disable modes, sizing/credit fields, invalidate-all, and status bits.

## Dependencies

These masks depend on matching register address definitions in the companion generated address header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_d.h`. Examples visible near that address header include `mmMC_ARB_HARSH_*`, `mmMC_FUS_*`, and `mmCHUB_ATC_L1_*` register addresses corresponding to the mask names in this chunk.

The header is included directly by `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.c`, alongside `gmc/gmc_7_0_d.h`. In contrast, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.c` includes `gmc/gmc_7_1_d.h` and `gmc/gmc_7_1_sh_mask.h`; this matters because many field names are shared across 7.0 and 7.1 headers and broad symbol searches can conflate generations.

Driver code typically consumes these macros by OR-ing `_MASK` constants or shifting values by `__SHIFT`. One visible usage pattern in `gmc_v7_0.c` builds a VM fault interrupt bit set from `VM_CONTEXT1_CNTL__..._ENABLE_INTERRUPT_MASK` constants and applies it to both `mmVM_CONTEXT0_CNTL` and `mmVM_CONTEXT1_CNTL`.

## Risks And Edge Cases

- The line range starts in the middle of `GMCON_MISC`; earlier `GMCON_MISC` fields are in the previous chunk. Any complete register-level summary must merge both chunks.
- Generated macro names include double `MASK` tokens where the hardware field itself contains `MASK`, for example `GMCON_MASK__STCTRL_SR_HANDSHAKE_MASK_MASK`, `VM_DUMMY_PAGE_FAULT_CNTL__DUMMY_PAGE_COMPARE_MASK_MASK`, `VM_FAULT_CLIENT_ID__MEMORY_CLIENT_MASK_MASK`, and `VM_L2_BANK_SELECT_MASKA__BANK_SELECT_MASK_MASK`. Parsers should split on the final `_MASK` suffix carefully.
- Several register fields are reserved or debug-oriented, such as `GMCON_PGFSM_CONFIG__RSRVD_MASK`, `GMCON_DEBUG__MISC_FLAGS`, and `CHUB_ATC_L1_DEBUG_TLB__DEBUG_ECO`. Writing arbitrary values risks undefined hardware behavior.
- Fault-control fields are security/stability sensitive. Incorrect `VM_CONTEXT*_CNTL` fault interrupt/default/save settings can suppress VM faults, redirect accesses to default pages, or lose diagnostic state.
- Invalidation fields are handshake-like hardware state. `VM_INVALIDATE_REQUEST` and `VM_INVALIDATE_RESPONSE` fields need polling/order handling in executable code; this header does not define those sequencing rules.
- `MC_FUS_DRAM_APER_DEF__LOCK_MC_FUS_DRAM_REGS` can lock fusion DRAM register programming. Misuse could prevent later reconfiguration until reset or a documented unlock path.
- Similar macro names across `gmc_7_0_sh_mask.h` and `gmc_7_1_sh_mask.h` make accidental include/order conflicts possible in files that include multiple ASIC generations.

## Unresolved Cross-Chunk References

- `GMCON_MISC` is incomplete in this chunk because fields before `CRITICAL_REGS_LOCK`, including `RENG_EXECUTE_*` and earlier stutter-control bits, are immediately before line 5145.
- Address definitions for all registers are outside this chunk in `gmc_7_0_d.h`; this chunk alone cannot map masks to MMIO offsets.
- Enum/value meanings for multi-bit fields such as `ALLOW_DEEP_SLEEP_MODE`, `START_MODE`, `STOP_MODE`, `PAGE_TABLE_DEPTH`, `PAGE_TABLE_BLOCK_SIZE`, cache sizing modes, arbitration modes, and priority values are not defined here.
- Runtime sequencing for PGFSM reads/writes, VM L2 invalidation, VM context setup, fault clearing, DRAM aperture programming, and CHUB ATC invalidate/status polling is defined in driver code or hardware docs, not in this macro block.
- The `MC_FUS_DRAM0_CS01_MASK`, `MC_FUS_DRAM1_CS01_MASK`, `MC_FUS_DRAM0_CS23_MASK`, and `MC_FUS_DRAM1_CS23_MASK` address macros appear in the companion address header between chip-select base and bank mapping addresses, but corresponding field masks are not present in this requested range.

