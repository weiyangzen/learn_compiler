# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5a2f8ef0c07c_0001: lines 1-2524
- chunk_15df97b2a77c_0002: lines 2525-2626

## Synthesized Findings

### chunk_5a2f8ef0c07c_0001 lines 1-2524

# Chunk Research: chunk_5a2f8ef0c07c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`
Line range: 1-2524

## Scope

This chunk is the opening portion of an AMDGPU ASIC register-offset header for UMC 6.7.0. It contains the license banner, the start of the include guard `_umc_6_7_0_OFFSET_HEADER`, one MCA UMC status/address map, and a large generated table of `#define` constants for UMC channel decoder registers. There is no executable C control flow in this slice; the functional surface is the exported macro namespace consumed by other AMDGPU register access code.

The visible chunk defines 2,372 macros, including the include-guard macro. Every register offset macro is paired with a `_BASE_IDX` macro that selects the register base index used by the AMDGPU register access helpers.

## APIs And Exported Macros

The public API is entirely preprocessor macros:

- Include guard: `_umc_6_7_0_OFFSET_HEADER`.
- MCA block macros for `umc_w_phy_umc0_mca_ip_umc0_mca_map`, base address comment `0x50f00`: `regMCA_UMC_UMC0_MCUMC_STATUST0`, `ADDRT0`, `MISC0T0`, `IPIDT0`, and `SYNDT0`, each with `_BASE_IDX 0`.
- UMC channel decoder macros under names of the form `regUMCCH<channel>_<umc_instance>_<register>` and `regUMCCH<channel>_<umc_instance>_<register>_BASE_IDX`.
- Register groups visible per channel include address decode registers (`BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`), address hashing registers (`AddrHashBank0` through `AddrHashBank5`), ECC counter registers (`EccErrCntSel`, `EccErrCnt`), and performance monitor registers (`PerfMonCtlClk`, `PerfMonCtrClk_Lo`, `PerfMonCtrClk_Hi`, `PerfMonCtl1` through `PerfMonCtl8`, and corresponding low/high counter halves).
- For `umc0` channels 0-3 only, this chunk also exposes `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`. Those fields are not present in the later visible blocks for `umc0` channels 4-7 or `umc1` through `umc3`.

## Address Block Coverage

Visible address blocks:

- Lines 28-41: `umc_w_phy_umc0_mca_ip_umc0_mca_map`, base `0x50f00`, 10 register/base-index macros.
- Lines 42-385: `umc0` channels 0-3, bases `0x50000`, `0x51000`, `0x52000`, and `0x53000`, 82 macros per channel.
- Lines 386-705: `umc0` channels 4-7, bases `0x150000` through `0x153000`, 76 macros per channel.
- Lines 706-1345: `umc1` channels 0-7, bases `0x250000` through `0x253000` and `0x350000` through `0x353000`, 76 macros per channel.
- Lines 1346-1985: `umc2` channels 0-7, bases `0x450000` through `0x453000` and `0x550000` through `0x553000`, 76 macros per channel.
- Lines 1986-2465: `umc3` channels 0-5, bases `0x650000`, `0x651000`, `0x652000`, `0x653000`, `0x750000`, and `0x751000`, 76 macros per channel.
- Lines 2466-2524: start of `umc3` channel 6, base `0x752000`, visible through `regUMCCH6_3_PerfMonCtr5_Hi` at offset `0x180b52`. This block is incomplete in this chunk.

The first four `umc0` channel decoder blocks use `_BASE_IDX 0` and offsets in the low range beginning at `0x0000`, `0x0400`, `0x0800`, and `0x0c00`. Starting at `umc0` channel 4 and continuing through the visible later blocks, `_BASE_IDX` is `1`, and offsets are presented in larger windows such as `0x40000`, `0x80000`, `0xc0000`, `0x100000`, `0x140000`, and `0x180000` plus channel-relative increments.

## Control Flow

There is no runtime control flow, no functions, and no conditional feature logic beyond the header guard. Inclusion control is:

1. The compiler/preprocessor checks `_umc_6_7_0_OFFSET_HEADER`.
2. If not already defined, the macro table becomes visible.
3. Downstream register access code can use the `reg...` offset macro with its matching `reg..._BASE_IDX` macro.

Because this is a constant table, behavior is determined by consumers that combine these offsets and base indexes with MMIO/register access helpers elsewhere in the AMDGPU driver.

## State And Data Model

The represented state is hardware register addressing metadata, not software-owned mutable state. The naming scheme encodes:

- UMC instance in the suffix after the underscore, for example `regUMCCH2_3_*` means channel 2 of UMC instance 3.
- Channel index in `UMCCH<channel>`.
- Register semantic name after the instance suffix.
- Register offset as the macro value.
- Register base segment as `_BASE_IDX`, either `0` or `1` in this visible chunk.

The repeated register layout implies a generated or specification-derived mapping where channel-relative offsets repeat across instances while higher address bits and base index distinguish physical register aperture placement.

## Dependencies

This chunk has no `#include` directives and declares no types. Its dependencies are implicit:

- It depends on the AMDGPU register access convention that pairs `regFOO` with `regFOO_BASE_IDX`.
- It is likely consumed by UMC driver code and by generated mask/shift headers for the same IP version, especially companion files named like `umc_6_7_0_sh_mask.h`.
- Correctness depends on ASIC register specifications for UMC 6.7.0 and on the base address/index tables used by AMDGPU's low-level register read/write macros.

## Risks

- Offset or `_BASE_IDX` mismatches are high impact because consumers will read or write the wrong hardware register. This is especially risky where the same channel-relative offset appears under multiple base indexes.
- The table is highly repetitive, so manual edits are error-prone. The missing `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap` macros in later blocks may be intentional hardware layout differences, but any generator/template drift would be hard to catch by inspection.
- The chunk boundary cuts through the `umc3` channel 6 block. Any analysis of per-channel completeness must include the next chunk.
- There is no local compile-time validation that each offset macro has a matching `_BASE_IDX`, that all channels have expected registers, or that address-block comments agree with macro values.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but not closed within line 1-2524; the terminating `#endif` must appear in a later chunk.
- `umc3` channel 6 is incomplete at the chunk boundary. The matching `_BASE_IDX` for `regUMCCH6_3_PerfMonCtr5_Hi` and the remaining performance counter macros are expected in the next chunk.
- Blocks for `umc3` channel 7 and any additional MCA, control, or later UMC blocks are outside this chunk.
- Consumers that define how `_BASE_IDX` maps to real MMIO base addresses are outside this header slice.


### chunk_15df97b2a77c_0002 lines 2525-2626

# Chunk Research: chunk_15df97b2a77c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`
Line range: 2525-2626

## Scope

This chunk is the final slice of the generated AMD UMC 6.7.0 register offset header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or runtime branches are defined here. The range closes the tail of the `UMCCH6_3` performance monitor register block, defines the `UMCCH7_3` decoder and performance monitor offsets, and ends the header guard with `#endif`.

The header starts with `_umc_6_7_0_OFFSET_HEADER`, so all macros in this chunk are exported as compile-time register address tokens for C code that includes `umc/umc_6_7_0_offset.h`.

## APIs And Data Defined

The chunk exposes register offset macros and matching base-index macros:

- `regUMCCH6_3_PerfMonCtr5_Hi_BASE_IDX` through `regUMCCH6_3_PerfMonCtr8_Hi_BASE_IDX` complete the preceding `UMCCH6_3` performance counter block. The visible offsets cover `PerfMonCtl6`, `PerfMonCtr6_Lo/Hi`, `PerfMonCtl7`, `PerfMonCtr7_Lo/Hi`, `PerfMonCtl8`, and `PerfMonCtr8_Lo/Hi`, all with `BASE_IDX` value `1`.
- The `UMCCH7_3` address block is declared by comments as `umc_w_phy_umc3_umcch7_umcchdec` with base address `0x753000`.
- `regUMCCH7_3_BaseAddrCS0`, `AddrMaskCS01`, and `AddrSelCS01` define chip-select address decode registers.
- `regUMCCH7_3_AddrHashBank0` through `AddrHashBank5` define bank address hash registers.
- `regUMCCH7_3_EccErrCntSel` and `regUMCCH7_3_EccErrCnt` define ECC error count select/count register offsets.
- `regUMCCH7_3_PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi` define the clock performance counter.
- `regUMCCH7_3_PerfMonCtl1` through `PerfMonCtl8` and matching `PerfMonCtr*_Lo/Hi` define eight programmable performance monitor counter slots.

All visible `UMCCH7_3` macros use `BASE_IDX` value `1`. Offsets run from decoder/configuration values at `0x180c00` through `0x180c37`, then ECC/performance monitor offsets from `0x180f28` through `0x180f5b`.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in downstream register-access flows:

1. AMDGPU code includes `umc/umc_6_7_0_offset.h` and the companion `umc/umc_6_7_0_sh_mask.h`.
2. Code obtains an MMIO register base with helpers such as `SOC15_REG_OFFSET(UMC, 0, reg...)`.
3. Per-channel code may add a runtime channel/UMC offset, then read or write through helpers such as `RREG32_PCIE`, `WREG32_PCIE`, or `RREG64_PCIE`.
4. Field values are assembled or decoded with mask macros from `umc_6_7_0_sh_mask.h`, for example `UMCCH0_0_EccErrCntSel` field masks in existing UMC v6.7 paths.

Search-visible UMC v6.7 implementation code currently uses canonical `regUMCCH0_0_*` offsets plus `get_umc_v6_7_reg_offset()` to reach each physical UMC/channel instance. That helper maps logical `(umc_inst, ch_inst)` to non-linear register spacing using `adev->umc.channel_offs` and `UMC_V6_7_INST_DIST`.

## State And Data Effects

The chunk has no local mutable state and performs no reads or writes. Its constants describe hardware state that consumers can read or modify:

- Address decode state: base address, mask, select, and bank hashing registers for channel `UMCCH7_3`.
- ECC accounting state: selecting an ECC counter source and reading or resetting the counter.
- Performance monitoring state: enabling/configuring counter control registers and reading low/high counter values, including clock and eight event counters.

The visible companion mask header defines bit layouts for the same `UMCCH7_3` performance monitor names. For `PerfMonCtl*`, fields include event selection, read/write mask, priority mask, request size mask, bank select, VC select, subchannel mask, and enable. For counter high registers, fields include counter data, overflow, threshold count enable, and threshold count.

## Dependencies

- Direct include consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c`; both include `umc/umc_6_7_0_offset.h` and `umc/umc_6_7_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h` supplies the matching field shift/mask macros for register names in this chunk.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.h` supplies UMC topology constants such as `UMC_V6_7_UMC_INSTANCE_NUM`, `UMC_V6_7_CHANNEL_INSTANCE_NUM`, `UMC_V6_7_INST_DIST`, and `UMC_V6_7_PER_CHANNEL_OFFSET`.
- Register access depends on AMDGPU/SOC15 helper infrastructure, especially `SOC15_REG_OFFSET`, `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG*_PCIE`, and `WREG*_PCIE`.

## Risks And Invariants

- Numeric fidelity is the primary invariant. These offsets are generated hardware contract data; a wrong value can direct register access to the wrong UMC channel, counter, or decoder register.
- Macro spelling is API. Token-pasting helpers and generated-style code expect exact names like `regUMCCH7_3_PerfMonCtr8_Hi` and the matching `_BASE_IDX` macro.
- The base-index value must stay paired with the offset. Every visible `UMCCH7_3` macro uses `BASE_IDX 1`; changing only one side would misaddress through `SOC15_REG_OFFSET`.
- The chunk starts mid-block. `regUMCCH6_3_PerfMonCtr5_Hi` itself is on line 2524, outside this requested range, while its `_BASE_IDX` is line 2525 inside this chunk.
- Existing implementation code appears to prefer `regUMCCH0_0_*` plus computed offsets rather than direct `regUMCCH7_3_*` references. Direct use of `UMCCH7_3` macros should be checked against the non-linear channel mapping in `get_umc_v6_7_reg_offset()`.
- Because this is an offset header, field semantics are incomplete without the matching sh/mask header. Offset-only edits can compile while silently disagreeing with mask-level assumptions.

## Unresolved Cross-Chunk References

- Lines before 2525 define the start and earlier entries of the `UMCCH6_3` block, including `PerfMonCtl1` through `PerfMonCtr5_Hi`.
- Earlier chunks define `UMCCH7_3` sibling blocks and all other UMC/channel instances; this chunk alone cannot prove the full 4-by-8 UMC instance layout is complete.
- The matching `UMCCH7_3_*` field masks are in `umc_6_7_0_sh_mask.h`, not this offset header.
- Runtime logic that interprets address decode, ECC count, and performance monitor registers lives outside this chunk, mainly in `umc_v6_7.c` and common AMDGPU register helper code.
- The closing `#endif` is visible, but the opening guard and license/header metadata are outside the requested line range.

