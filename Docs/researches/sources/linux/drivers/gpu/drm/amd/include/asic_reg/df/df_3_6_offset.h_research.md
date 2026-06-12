# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_offset.h

## Purpose

This header maps AMD Data Fabric 3.6 register names to MMIO-style `mm...` offsets and SMN `smn...` addresses. It covers fabric config access, global clock gating, global DRAM/interleave control, performance monitor control/counter registers, indirect config access, DRAM base/limit SMN addresses, and hardware assert mask registers.

## Important APIs/Data Structures

- `_df_3_6_OFFSET_HEADER` is the include guard.
- `mmFabricConfigAccessControl`, `mmDF_PIE_AON0_DfGlobalClkGater`, `mmDF_CS_UMC_AON0_DfGlobalCtrl`, `mmDF_CS_UMC_AON0_DramBaseAddress0`, and `mmDF_GCM_AON0_DramMegaBaseAddress0` expose base-indexed register offsets.
- `smnPerfMonCtlLo0` through `smnPerfMonCtlHi7` define performance monitor control-address pairs.
- `smnPerfMonCtrLo0` through `smnPerfMonCtrHi7` define performance counter-address pairs.
- `smnDF_PIE_AON_FabricIndirectConfigAccessAddress3`, `smnDF_PIE_AON_FabricIndirectConfigAccessDataLo3`, and `smnDF_PIE_AON_FabricIndirectConfigAccessDataHi3` define indirect fabric config access addresses.
- `smnDF_CS_UMC_AON0_DramBaseAddress0` and `smnDF_CS_UMC_AON0_DramLimitAddress0` expose SMN memory range registers.
- `mmDF_CS_UMC_AON0_HardwareAssertMaskLow` and `mmDF_NCS_PG0_HardwareAssertMaskHigh` define hardware assert mask offsets.

## Control Flow

There is no executable flow. The file is a compile-time address table. Downstream register-access functions decide whether a symbol is used through MMIO/indexed access or SMN access.

## Dependencies

The file has no includes and no type dependencies. It relies on consumers selecting the corresponding `df_3_6_sh_mask.h` field macros for bit operations and `df_3_6_default.h` for the default of `FabricConfigAccessControl`.

## Integration Points

This header integrates with AMDGPU DF setup, monitoring, memory topology discovery, and error-handling code. The performance monitor addresses are likely consumed by DF perf-event paths, while DRAM base/limit and hardware assert mask registers support memory routing and fault control logic.

## Risks

- It mixes `mm...` offset macros and `smn...UL` absolute SMN address macros; using the wrong register accessor would be a functional bug.
- Performance monitor registers are split into low/high control and counter halves, so callers must preserve pairing and ordering.
- The hardware assert mask registers have base index `0` here, unlike newer DF 4.x headers in this group that use `reg...` names and base index `4`.
- Duplicate semantic names exist between `mmDF_CS_UMC_AON0_DramBaseAddress0` and `smnDF_CS_UMC_AON0_DramBaseAddress0`; the prefix is essential.

## Test/Build Signals

Build-time validation confirms macro spelling and visibility. Runtime signals include successful DF perf counter programming, correct DRAM base/limit decoding, successful indirect fabric config access through the address/data pair, and absence of hardware assert mask register-access failures.
