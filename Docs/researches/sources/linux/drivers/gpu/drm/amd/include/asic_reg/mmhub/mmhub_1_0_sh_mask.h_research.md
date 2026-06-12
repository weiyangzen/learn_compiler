# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_64c9af826a48_0001: lines 1-2368
- chunk_8df3dc10b780_0002: lines 2369-4744
- chunk_33165a05c374_0003: lines 4745-7096
- chunk_17a3c71eca01_0004: lines 7097-9533
- chunk_c3c4cac2892c_0005: lines 9534-10249

## Synthesized Findings

### chunk_64c9af826a48_0001 lines 1-2368

# Chunk Research: chunk_64c9af826a48_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 1-2368

## Scope

This chunk is the opening slice of the generated AMD MMHUB 1.0 shift/mask header. It contains the copyright/license block, the start of the include guard, the `mmhub_dagbdec` address-block marker, and 2,179 C preprocessor `#define` entries. There are no functions, structs, enums, executable statements, or data objects.

The macro API follows the standard generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives a field's low bit, and `REGISTER__FIELD_MASK` gives the bit mask. Consumers combine these field constants with matching register address macros from `mmhub_1_0_offset.h` and AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, and `WREG32`.

## APIs And Data Defined

The visible API describes MMHUB DAGBDEC register fields for `DAGB0` and the beginning of `DAGB1`:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: per-read-client routing and arbitration fields for `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgent high/low thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD count.
- `DAGB0_RD_*` common control registers: read-side SCLK/window/IO-level controls, GMI credits and burst/timer values, read address DAGB enable/jump-ahead/self-init/whoami fields, output per-VC burst and lazy timer fields, clock-gating test/override controls, per-client address burst and lazy timer tables, per-VC credit/bandwidth/OSD controls, miscellaneous credit and UTCL2 client ID fields, TLB credits, and read-client pending status masks.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI15`: write-client equivalents of the read-client routing and arbitration fields.
- `DAGB0_WR_*` common control registers: write-side SCLK/window/IO-level controls, GMI controls, write address/data DAGB enable and per-client burst/timer tables, per-VC credit/bandwidth/OSD controls, miscellaneous write credits, TLB credits, write data and atomic/OSD credits, and write-client pending status masks including DBUS ask/go pending.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: delay injection/select fields, EA VC remapping, bandwidth initialization/gap timing, urgent boost/halt controls, clock-gating disable bits, EA request busy-disable bits, and swap control.
- `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, and `DAGB0_RD_CREDITS_FULL`: packed status masks for FIFO and credit fullness/emptiness.
- `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`: performance counter value, compare, selection, mode, enable, clear, trigger, and saturation-control fields.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE17`: full-register reserve field masks.
- `DAGB1_RDCLI0` through `DAGB1_RDCLI15` and read-side common fields through the start of `DAGB1_RD_CNTL_MISC`: a second DAGB instance mirroring the `DAGB0` read-side layout for client controls, read common controls, address DAGB controls, clock-gating controls, per-client burst/timer tables, and `RD_VC0_CNTL` through `RD_VC7_CNTL`.

Many groups are intentionally regular. The read and write client macros use the same bit layout across clients 0-15. Per-VC tables pack eight 4-bit entries into one 32-bit register. Per-client burst/timer tables are split into `CLIENT0`-`CLIENT7` and `CLIENT8`-`CLIENT15` registers. Per-TLB credit registers pack six 5-bit TLB credit fields.

## Control Flow

There is no runtime control flow in this chunk. The constants affect driver control flow only indirectly when implementation files assemble, mask, compare, or decode hardware register values.

Typical use is:

1. A MMHUB 1.0 consumer includes `mmhub_1_0_offset.h` for register addresses and this header for field positions and masks.
2. The consumer builds or reads a 32-bit register value with field helpers or direct bit operations.
3. The resulting value is written to or read from the MMHUB hardware register through AMDGPU MMIO accessors.

The fields in this chunk mostly support DAGB arbitration, virtual-channel mapping, credit accounting, clock-gating controls, pending-state polling, and performance counter programming. The pending and FIFO/credit status registers are read-oriented API surfaces; the credit, bandwidth, limiter, remap, and clock-gating fields are write-oriented programming surfaces.

## State And Data Effects

The header itself has no mutable state and performs no I/O. It describes hardware state that can be changed or observed by MMHUB consumers:

- Client and VC state: client-to-virtual-channel selection, urgent thresholding, max/min bandwidth windows, OSD limiting, and max OSD counts.
- Credit state: storage, EA, IO EA, TLB, write data, atomic, DLOCK, and OSD credit fields used to size or observe MMHUB flow-control pools.
- DAGB routing state: address/data DAGB enable bits, jump-ahead controls, self-init disable, `WHOAMI`, and packed per-client burst/timer settings.
- Clock/power state: clock-gating delay/hysteresis fields, soft-stall override, light-sleep override bits, and `DAGB0_CNTL_MISC2` clock-gating disable bits.
- Status/diagnostic state: pending-client masks, FIFO empty/full masks, credit-full masks, reserve registers, and performance counter selection/result controls.

Because the constants are compile-time metadata, local memory safety is not a concern. The primary effect of a bad constant is silent MMIO misprogramming: consumers may set, clear, preserve, poll, or decode the wrong hardware bits.

## Dependencies

- Direct MMHUB 1.0 include consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v4_0.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c` includes the matching MMHUB 1.0 offset header and participates in the same generation's memory-controller/MMHUB programming surface, though it does not include this shift/mask header in the observed include list.
- The matching register-address data is outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h`. Default reset values are in `mmhub_1_0_default.h`.
- The field macro names are part of the generated AMDGPU register API. Token-pasting helpers depend on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Similar DAGBDEC layouts appear in other MMHUB generation headers such as `mmhub_2_0_0_sh_mask.h`, but those are not substitutes for MMHUB 1.0 values.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can re-route clients, corrupt credit sizing, disable the wrong clock-gating path, or break polling of pending/full/empty status.
- Macro spelling and instance numbering are API. Renaming `DAGB0_RDCLI13__MAX_OSD_MASK`, changing `RDCLI`/`WRCLI` indices, or swapping `DAGB0` and `DAGB1` prefixes can break token-pasted consumers or compile while programming the wrong instance.
- Repeated blocks must remain structurally aligned. Client 0-15, VC 0-7, TLB 0-5, reserve 0-17, and perf counter 0-2 groups are copy-patterned; a single divergent field in one instance may be hard to notice in review.
- Several masks intentionally cover all 32 bits, including pending `BUSY`, reserve, and counter-low fields. Consumers must not assume every macro describes a narrow field.
- Some names have hardware-specific semantics that are not explained in this header (`OSD`, `EA`, `DLOCK`, `UTCL2_CID`, `DAGB`, `GMI`, `CGTT`). Correct behavior depends on the hardware register database and surrounding driver code, not this file alone.
- The chunk ends mid-register group at `DAGB1_RD_CNTL_MISC`; completeness checks for that group must include the next chunk before treating the register description as complete.

## Unresolved Cross-Chunk References

- Lines after 2368 complete `DAGB1_RD_CNTL_MISC` by adding the remaining masks for `IO_EA_CREDIT`, `STOR_CC_LEGACY_MODE`, `EA_CC_LEGACY_MODE`, and `UTCL2_CID`.
- Later chunks are expected to continue `DAGB1` read-side status fields, `DAGB1` write-side client/control fields, later MMHUB register blocks, and the closing `#endif` for `_mmhub_1_0_SH_MASK_HEADER`.
- The source chunk starts the include guard but does not close it within lines 1-2368.
- Register offsets, base indices, and reset defaults are not derivable from this chunk; they must be resolved from `mmhub_1_0_offset.h` and `mmhub_1_0_default.h`.
- The visible macros do not identify which DAGB clients correspond to display, UVD, VCE, graphics, or other engines. That mapping is outside this shift/mask header and must be inferred from MMHUB programming code or the AMD register database.


### chunk_8df3dc10b780_0002 lines 2369-4744

# Chunk Research: chunk_8df3dc10b780_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 2369-4744

## Scope

This chunk is a middle slice of the generated MMHUB 1.0 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts inside `DAGB1_RD_CNTL_MISC`, after that register's shift definitions and first mask definitions, and then covers the rest of the visible `DAGB1` read/write DAGB field definitions. At line 3380 it enters `addressBlock: mmhub_ea_mmeadec` and defines `MMEA0` DRAM, address-normalization/address-decode, and IO arbitration fields. The range ends inside `MMEA0_IO_WR_PRI_URGENCY_MASK`, after the mask definitions for `CID0_MASK` through `CID23_MASK`; `CID24_MASK` through `CID31_MASK` continue after the requested range.

## APIs And Data Defined

- The public surface is generated `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,174 `#define` directives: 1,089 shift constants and 1,085 mask constants. The imbalance is expected because both ends of the chunk cut through register field groups.
- Shift macros encode the bit offset for a field inside a 32-bit MMIO register. Mask macros encode the field's bit mask, usually with an `L` suffix.
- These macros are consumed by AMDGPU register-field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and register-table/golden-setting code that combines a register name, field name, shift, and mask through token pasting.
- Register offset constants are not defined in this file. They come from the matching `mmhub_1_0_offset.h`.

Major visible register families:

- `DAGB1_RD_CNTL_MISC` tail: mask constants for read-side pool/EA credits, legacy credit modes, and `UTCL2_CID`; shifts for this register are before the chunk.
- `DAGB1_RD_TLB_CREDIT` and read pending status registers: TLB0-TLB5 credit fields and 32-bit `BUSY` masks for read ask/go/global-send/TLB/OARB/OSD pending state.
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15`: repeated write-client configuration fields for virtual channel, TLB credit checking, high/low urgency thresholds, max/min bandwidth, OSD limiter enable, and max outstanding requests.
- `DAGB1` write path control: `WR_CNTL`, `WR_GMI_CNTL`, address/output/data DAGB control, max burst, lazy timer, clock-gating/test controls, write VC0-VC7 controls, write miscellaneous credits, TLB/data/misc credit distribution, write pending status, and DBUS pending status.
- `DAGB1` global/debug/perf state: `DAGB_DLY`, `CNTL_MISC`, `CNTL_MISC2`, FIFO empty/full indicators, credit-full indicators, performance counter low/high registers, perf-counter configuration, result control, and reserve registers.
- `MMEA0_DRAM_*` arbitration: client-to-group maps for read/write clients, group-to-VC maps, lazy timers, CAM controls, page burst, priority age/queuing/fixed/urgency coefficients, and priority quantum thresholds.
- `MMEA0_ADDRNORM_*` and `MMEA0_ADDRDEC*`: normalized base/limit/offset/hole controls, bank and miscellaneous address-decode masks, DRAM address hash controls, harvest enable, base addresses for CS and secondary CS entries, address masks/config/selection, column selectors, and row-mask selectors for two address decoders.
- `MMEA0_IO_*` arbitration: IO client-to-group maps, combine flush controls, group burst, read/write priority age/queuing/fixed/urgency controls, and per-CID urgency mask fields.

## Control Flow

There is no runtime control flow in this chunk. It influences execution only through compile-time macro expansion in code that reads or writes MMHUB registers.

Typical consuming flow:

1. A MMHUB/DCE/GMC source includes `mmhub_1_0_offset.h` and `mmhub_1_0_sh_mask.h`.
2. Code reads a register through `RREG32_SOC15` or writes it through `WREG32_SOC15`, using the offset macro from `mmhub_1_0_offset.h`.
3. Field helper macros paste the symbolic register and field names into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. The helper clears, shifts, masks, or extracts the field value before writing back or interpreting hardware state.

Incorrect constants in this chunk can redirect field updates within the correct register word rather than redirecting the whole MMIO address. That can still alter scheduling, arbitration, credit, clock-gating, address-decode, or performance-monitor behavior.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its macros describe hardware register layout for MMHUB 1.0 fields.
- Hardware state affected by consumers includes DAGB read/write credits, client scheduling, virtual-channel routing, outstanding request limits, write data/address buffering, clock-gating controls, pending/busy status, FIFO/credit fullness, performance counter configuration/results, MMEA DRAM and IO priority policy, address normalization, DRAM/GMI address decoding, chip-select mapping, row/column selection, address hashing, and urgency masking per client ID.
- Repeated `DAGB1_WRCLI*` and `DAGB1_WR_VC*` definitions encode per-client/per-virtual-channel state. A copy/paste or generation error in one instance can affect only a subset of MMHUB clients while leaving neighboring instances apparently valid.
- `MMEA0_ADDRDEC0_*` and `MMEA0_ADDRDEC1_*` are parallel address decoder sets; consumers must preserve the decoder number, CS pair, and secondary-CS suffix when mapping memory topology.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h`.
- Default values for this IP version are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_default.h`.
- Direct include users visible in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v4_0.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c` includes the offset header and uses `mmDAGB1_WRCLI2` in MMHUB golden settings; the field definitions in this chunk describe how that register word is partitioned even when the golden-setting path writes a mask/value pair directly.
- Register access depends on SOC15/MMIO helper infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, and field helper macros from the broader AMDGPU headers.
- Related generated MMHUB versions, such as `mmhub_1_7_sh_mask.h`, `mmhub_1_8_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and `mmhub_9_1_sh_mask.h`, contain similar field groups but are distinct ASIC contracts and should not be assumed numerically interchangeable.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can preserve compilation while programming the wrong bits.
- The macro naming convention is API, not decoration. Token-pasting helpers depend on the exact register prefix, field spelling, and `__SHIFT` or `_MASK` suffix.
- Shift/mask pairs are expected for each field in the complete file, but this chunk has valid boundary exceptions: the opening `DAGB1_RD_CNTL_MISC` masks lack their local shifts, and the closing `MMEA0_IO_WR_PRI_URGENCY_MASK` shifts/masks are incomplete.
- Full-width status registers such as pending `BUSY`, FIFO empty/full, credit-full, perf-counter low/high, and reserve registers intentionally use `0xFFFFFFFFL` masks with shift zero. Validators should not flag these as suspicious merely because they cover the whole register.
- Repeated client and VC blocks must remain structurally identical where generated that way. An off-by-one instance name, e.g. `WRCLI10` versus `WRCLI11`, would compile but target the wrong symbolic client.
- Address-decode fields are topology-sensitive. Mistakes in bank/channel/CS/RM masks, row/column selectors, secondary-CS selectors, or hash controls can produce memory placement or interleave bugs that are difficult to diagnose from high-level VM code.
- Some later ASIC headers rename or extend similar fields. Cross-version porting must compare the exact MMHUB version rather than copying masks by visual similarity.

## Unresolved Cross-Chunk References

- Lines before 2369 contain the beginning of `DAGB1_RD_CNTL_MISC`, including the field shifts and earlier masks for `STOR_POOL_CREDIT` and `EA_POOL_CREDIT`.
- Lines after 4744 contain the remaining `MMEA0_IO_WR_PRI_URGENCY_MASK__CID24_MASK_MASK` through `CID31_MASK_MASK`, followed by IO priority quantum fields and the rest of the `MMEA0` block.
- The include guard, license, earlier `DAGB0`/`DAGB1` read-side definitions, later MMHUB blocks, and closing `#endif` are outside this chunk.
- Runtime behavior is implemented in MMHUB, GMC, display, UVD, VCE, and SOC15 helper code. This chunk only supplies the bitfield constants consumed by those paths.
- The authoritative register generator or hardware database is not present in the chunk, so the reason for field widths, reserved gaps, and duplicated repeated block shapes remains external.


### chunk_33165a05c374_0003 lines 4745-7096

# Chunk Research: chunk_33165a05c374_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 4745-7096

## Scope

This chunk is a generated AMDGPU MMHUB 1.0 register field mask/shift header slice. It contains only C preprocessor constants for MMEA register bitfields, using the usual generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, enums, or local executable statements. The effective API is the macro surface consumed by SOC15 register helpers and MMIO read/modify/write code elsewhere in the AMDGPU driver.

## Register Areas Covered

The chunk begins inside `MMEA0_IO_WR_PRI_URGENCY_MASK`, covering only `CID24_MASK` through `CID31_MASK` in this range. The earlier client-ID masks for that same register are in the previous chunk.

Lines 4753-5297 complete the visible MMEA0 block with IO priority quantum thresholds, SDP arbitration/priority/credit/reserve controls, request controls, miscellaneous QoS/debug/error bits, latency sampling, performance counters, EDC counters, DSM/error-injection controls, clock-gating test controls, EDC mode/status, and `MISC2`.

Lines 5298-5716 start the MMEA1 block with DRAM client-to-group maps, group-to-VC maps, lazy controls, read/write CAM controls, page burst controls, read/write priority aging/queuing/fixed/urgency/quantum registers, and address-normalization registers.

Lines 5717-6266 define MMEA1 DRAM address decode fields, including bank configuration, miscellaneous address decode configuration, address hash controls for banks/PC/chip-selects, harvest enable, address decoder 0 and 1 base addresses, masks, address configuration, address selection, column selection, and row-mask selection for primary and secondary chip-select pairs.

Lines 6277-6715 define MMEA1 IO path mapping and priority controls: read/write client-to-group maps, combine flush controls, group burst controls, priority aging/queuing/fixed/urgency registers, full `CID0`-`CID31` urgency masks for read and write paths, and read/write priority quantum thresholds.

Lines 6724-7096 define MMEA1 SDP, monitoring, EDC, and DSM fields: SDP arbitration, final arbitration limits and read-only VC bits, DRAM/IO priority nibbles, tag and VC credit reserve registers, request controls, miscellaneous status/control bits, latency sampling, performance counters, EDC counters, and the beginning of DSM control register `MMEA1_DSM_CNTLA`.

## APIs And Consumers

The macros are compile-time constants for field extraction and composition. Consumers typically pair these definitions with register-offset macros from the matching generated `*_d.h` header and with helper macros such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or equivalent AMDGPU/SOC15 accessors.

The chunk is known to be consumed by MMHUB EDC handling code. For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` references `MMEA0_EDC_CNT`, `MMEA0_EDC_CNT2`, `MMEA1_EDC_CNT`, and related fields through `SOC15_REG_FIELD(...)` entries. This confirms that at least the EDC counter macros here form part of a driver-visible table for reporting or handling memory error counters.

The register names indicate two parallel MMEA instances, `MMEA0` and `MMEA1`. `MMEA0` is only partially represented in this chunk, while `MMEA1` is represented from its DRAM mapping block through part of its DSM controls.

## Control Flow

There is no local C control flow in this header. The implied hardware programming flow is external:

- Priority programming code maps DRAM and IO client IDs into groups, maps groups into virtual channels, configures aging/queuing/fixed/urgency policy, applies urgency masks, and programs quantum thresholds.
- Address decode setup code configures base/limit/offset, bank mapping, hashing, chip-select masks, selection muxes, and row/column selection fields before the MMHUB path can route memory traffic correctly.
- SDP setup code programs arbitration burst limits, priority nibbles, tag limits, response credits, and VC reserve pools that gate transaction scheduling.
- Monitoring code configures latency samplers and performance counters, then reads low/high counter values or result-control status fields.
- Reliability and debug code reads EDC counters, configures EDC mode/status, and may use DSM/error-injection controls for diagnostics.

All ordering, polling, locking, and reset sequencing is in consumers or hardware documentation, not in this chunk.

## State

The state modeled here is hardware-visible register state:

- Traffic classification state: DRAM and IO client-to-group maps, group-to-VC maps, urgency masks by client ID, and read/write priority settings.
- Arbitration and credit state: burst limits, read-only VC flags, tag limits, read/write response credits, VC credit reserves, and request control fields.
- Address routing state: address normalization, DRAM bank configuration, hash selection, harvest enablement, chip-select base/mask/configuration, address-selection fields, column selection, and row-mask selection.
- Observability state: latency sampler filters, performance counter selectors/modes/enable/clear bits, counter values, and result counter control fields.
- Reliability/debug state: EDC counter fields for SEC/DED/SED counts across DRAM, IO, GMI, tag, command, data, and page memories; DSM irritator data, single-write controls, and error-injection controls.
- Miscellaneous control state: gating/test controls, miscellaneous status/control masks, and MMEA0/MMEA1-specific request and debug fields.

## Dependencies

This header depends on sibling generated address headers for the `mm<REGISTER>` offsets. It also depends on AMDGPU/SOC15 register access helpers to combine offsets, instances, masks, and shifts into actual MMIO operations.

The values are hardware contract data. There is no runtime validation that a field value fits a mask, that a mask/shift pair belongs to the intended register, or that a register exists on a particular ASIC revision. Those checks, if any, must occur in higher-level MMHUB and ASIC-specific code.

## Risks

- A wrong mask or shift silently changes MMIO programming. Since these are raw constants, misuse is compile-time valid but can alter unrelated hardware bits.
- Many MMEA0 and MMEA1 fields are structurally similar. Copying a field between instances or between DRAM and IO paths can compile while targeting the wrong register or traffic class.
- Several groups use repeated field names such as `GROUP0_THRESHOLD`, `VC0`, `CID<n>_MASK`, `PRIORITY`, `ENABLE`, and `CLEAR`. Consumers must keep the register prefix intact when using field helper macros.
- Full-width and high-bit masks use `L` suffixed constants. Consumers should avoid signed-width assumptions and should use the driver’s normal unsigned register types.
- DSM and EDC fields are diagnostic/reliability controls. Incorrect writes can change error-injection behavior or clear/alter status that other error handling expects.
- The chunk starts and ends in the middle of register families, so a report or generator that treats this range as complete would miss fields from adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 4745 contain the start of `MMEA0_IO_WR_PRI_URGENCY_MASK`, including `CID0_MASK` through `CID23_MASK`, and earlier MMEA0 register groups.
- Lines after 7096 continue `MMEA1_DSM_CNTLA` with `GMIRD_PAGEMEM` and `GMIWR_PAGEMEM` fields, then continue into later MMEA1 DSM/error-injection and possible trailing MMHUB register groups.
- Register address definitions for all `MMEA*` names are outside this `*_sh_mask.h` chunk and must be resolved through the corresponding MMHUB generated address header.
- Enumerated meanings, reset values, valid programming sequences, and per-ASIC availability are not encoded here; they must be inferred from hardware documentation or from AMDGPU MMHUB consumer code.


### chunk_17a3c71eca01_0004 lines 7097-9533

# Chunk Research: chunk_17a3c71eca01_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 7097-9533

## Overview

This chunk is a generated AMD MMHUB 1.0 ASIC register shift/mask header fragment. It contains only preprocessor constants and generated register/address-block comments; there are no functions, structs, includes, conditionals, or executable statements in the visible range.

The range starts inside the tail of the `MMEA1_DSM_CNTLA` mask list, then covers the rest of several MMEA1 diagnostic/control registers, multiple MMHUB power-controller (`PCTL`) blocks, L1 TLB status and performance counter fields, UTC L2/VM L2 control and protection-fault fields, all `VM_CONTEXT[0-15]_CNTL` field layouts, all invalidate-engine semaphore/request/ack/address-range layouts for engines 0-17, all VM context page-table base and start-address fields, and the beginning of the VM context page-table end-address sequence through `VM_CONTEXT3_PAGE_TABLE_END_ADDR_LO32`.

## APIs

The exported API is the macro namespace for MMIO bitfield composition and extraction:

- Register-field shifts use the form `<REGISTER>__<FIELD>__SHIFT`.
- Register-field masks use the form `<REGISTER>__<FIELD>_MASK`.
- Mask constants use hexadecimal 32-bit values with an `L` suffix; shift constants are hexadecimal bit positions.
- Address-block comments group generated hardware areas such as `mmhub_pctldec`, `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, `mmhub_l1tlb_vml1prdec`, `mmhub_utcl2_atcl2dec`, `mmhub_utcl2_vml2pfdec`, and `mmhub_utcl2_vml2vcdec`.

Main macro surfaces visible in this chunk:

- `MMEA1_DSM_CNTL2` and `MMEA1_DSM_CNTL2A` expose error-injection enables, injection-delay selectors, and global inject delay for DRAM/GMI/IO read/write command, data, page, and return tag memories. The chunk also includes tail `MMEA1_DSM_CNTLA` masks and empty comments for `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B`.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, and `MMEA1_MISC2` expose clock-gating override delays, EDC bypass/count/DED propagation controls, SDP response error status and clear bits, and CSGROUP arbitration/burst-limit fields.
- `PCTL_MISC`, `PCTL_MMHUB_DEEPSLEEP`, `PCTL_MMHUB_DEEPSLEEP_OVERRIDE`, `PCTL_PG_IGNORE_DEEPSLEEP`, and `PCTL_PG_DAGB` expose global MMHUB power-controller deep-sleep, idle-threshold, ACK-ignore, PGFSM status, and DS0-DS16 control bits.
- `PCTL[0-2]_RENG_*`, `PCTL[0-2]_MISC`, and `PCTL[0-2]_STCTRL_REGISTER_SAVE_*` expose register-engine RAM index/data, execute-on-power-up/now/register-update controls, critical register locks, tile idle thresholds, register-save ranges, and register-save exclusion slots for three PCTL instances.
- `MC_VM_MX_L1_TLB[0-7]_STATUS` exposes per-L1 TLB busy and parity-error flags.
- `MC_VM_MX_L1_PERFCOUNTER[0-3]_CFG`, `MC_VM_MX_L1_PERFCOUNTER_RSLT_CNTL`, `MC_VM_MX_L1_PERFCOUNTER_LO`, and `MC_VM_MX_L1_PERFCOUNTER_HI` expose L1 performance-counter event selection, mode, enable/clear, start/stop triggers, counter values, and compare values.
- `ATC_L2_*` exposes address-translation-cache L2 request-credit, cache invalidation, cache data, parity status, memory power, and clock-gating fields.
- `VM_L2_CNTL*`, `VM_L2_STATUS`, `VM_DUMMY_PAGE_FAULT_*`, `VM_L2_PROTECTION_FAULT_*`, `VM_L2_CONTEXT1_IDENTITY_APERTURE_*`, `VM_L2_CONTEXT_IDENTITY_PHYSICAL_OFFSET_*`, `VM_L2_MM_GROUP_RT_CLASSES`, `VM_L2_BANK_SELECT_RESERVED_CID*`, `VM_L2_CACHE_PARITY_CNTL`, and `VM_L2_CGTT_CLK_CTRL` expose VM L2 cache enable/sizing/invalidation, address-mode, identity aperture, dummy-page fault, protection fault, parity injection/checking, reserved-client bank selection, real-time class grouping, and clock-gating fields.
- `VM_CONTEXT[0-15]_CNTL` exposes repeated per-context enable, page-table depth/block size, retry policy, and per-fault interrupt/default controls.
- `VM_CONTEXTS_DISABLE` exposes one disable bit for each VM context 0-15.
- `VM_INVALIDATE_ENG[0-17]_SEM`, `REQ`, `ACK`, and `ADDR_RANGE_{LO32,HI32}` expose per-engine invalidation semaphores, per-VMID invalidate request and acknowledgement bitmaps, flush type, L1/L2 PTE/PDE invalidation control bits, protection-fault-status clear requests, and logical page address ranges.
- `VM_CONTEXT[0-15]_PAGE_TABLE_BASE_ADDR_{LO32,HI32}` and `VM_CONTEXT[0-15]_PAGE_TABLE_START_ADDR_{LO32,HI32}` expose page directory entry and logical start page fields for all contexts. `VM_CONTEXT[0-3]_PAGE_TABLE_END_ADDR_*` begins at the chunk tail, but context 3 is incomplete here.

No callable C API is implemented in this chunk. Runtime code consumes these constants through AMDGPU register helper macros that combine matching offset symbols with these generated `__SHIFT` and `_MASK` definitions.

## Control Flow

There is no runtime control flow. The only ordering is generated register-map order:

1. Finish MMEA1 data-storage/error-injection and local control/status fields.
2. Enter `mmhub_pctldec` and define global and per-instance power-controller/deep-sleep/register-save bit layouts.
3. Enter L1 TLB address blocks for status and performance counter control/readback.
4. Enter UTC L2 and VM L2 address blocks for ATC L2, VM L2 cache, fault, identity mapping, parity, and clock-gating bit layouts.
5. Enter `mmhub_utcl2_vml2vcdec` and enumerate VM context controls, invalidate engines, invalidate ranges, and page-table address registers.

Driver control paths are outside this header. They will typically read-modify-write registers by masking and shifting values with these macros. The generated ordering matters mainly for human review and diffing against the hardware register database, not for C execution.

## State

This chunk defines static compile-time state: the bit layout contract between the driver and MMHUB 1.0 hardware. The state is immutable in C, but each macro controls how mutable hardware state is programmed or decoded.

Important state groups:

- Error injection and diagnostics: DSM control fields select which command/data/page/tag memories inject errors, when injection occurs, and how MMEA1 error status is cleared or reported.
- Power and clock state: MMEA1 and L2 `CGTT_CLK_CTRL`, `PCTL_*_DEEPSLEEP`, `PCTL_PG_*`, `ATC_L2_MEM_POWER_LS`, and `PCTL[0-2]_MISC` fields govern deep sleep, memory light sleep, clock-gating hysteresis, and force/override bits.
- Register-save state: `PCTL[0-2]_STCTRL_REGISTER_SAVE_RANGE*` and `*_EXCL_SET*` define ranges and exclusions used by power-management save/restore logic.
- Translation cache and performance state: L1 TLB busy/parity status, L1 performance-counter configuration/result controls, ATC L2 cache data/status, and VM L2 cache sizing/update/invalidation fields.
- Fault handling state: dummy page fault address/control, protection fault enable/default/interrupt/crash policy, client-ID interrupt masks, fault status fields (`CID`, `RW`, `ATOMIC`, `VMID`, `VF`, `VFID`), fault logical address, and default physical fault address.
- Identity mapping state: context-1 identity aperture low/high bounds and physical offset fields.
- VM context state: per-context enablement, page-table format, retry behavior, individual fault interrupt/default routing, bulk context disable bits, page table base/start/end address registers, and invalidate-engine semaphores/requests/acks/ranges.

The repeated `VM_CONTEXT[0-15]_*` and `VM_INVALIDATE_ENG[0-17]_*` series are semantically separate hardware instances even when their bit layouts are identical.

## Dependencies

This fragment depends on adjacent parts of the same generated header for the file guard, earlier MMEA1 fields, and later VM context page-table end-address fields. It also depends on the matching register offset header for MMHUB 1.0, because shift/mask macros are useful only when paired with the corresponding register offsets.

Expected downstream consumers are AMDGPU MMHUB/GMC code paths that program GPU virtual memory, invalidate TLBs, configure page-table bases/ranges, handle VM faults, and control MMHUB power/clock/debug registers. Typical helper dependencies include register access macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `WREG32`, `RREG32`, or generated field-list helpers that resolve to these symbols.

The numeric values are hardware-generation specific. Similar macro names in other `mmhub_*_sh_mask.h` headers or other ASIC generations cannot be substituted safely.

## Risks

- The chunk starts at line 7097 after the beginning of `MMEA1_DSM_CNTLA`; only the final four masks for that register are visible here. A merged per-file report must use the previous chunk for the complete `MMEA1_DSM_CNTLA` shift/mask set.
- `MMEA1_DSM_CNTLB` and `MMEA1_DSM_CNTL2B` appear only as comments with no field macros in this range. That may be intentional generated output, but validation against the offset/header generator is needed before assuming those registers have no fields.
- The chunk ends at line 9533 in the middle of the page-table end-address series, after `VM_CONTEXT3_PAGE_TABLE_END_ADDR_LO32` and before its `HI32` field plus contexts 4-15. The next chunk is required for complete VM context end-bound coverage.
- These macros directly affect MMIO bit manipulation. A wrong shift, mask, or instance number can silently write the wrong hardware bits, causing VM faults, stale TLB entries, incorrect page-table bounds, broken fault attribution, or bad power-management behavior.
- Repeated instance families create copy/paste risk. `VM_CONTEXT0` through `VM_CONTEXT15`, invalidate engines 0-17, and PCTL instances 0-2 must preserve intended per-instance differences such as PCTL0's wider register-engine index/range fields versus PCTL1/2.
- Several fields are security- and isolation-sensitive: VMID invalidation bitmaps, page-table base/start/end addresses, fault retry/default/interrupt controls, identity apertures, default fault physical addresses, and client-ID fault masks. Incorrect layouts can weaken isolation or make faults hard to diagnose.
- Error-injection and parity-force fields are diagnostic controls. If production paths write them accidentally due to mask drift, they can create artificial memory/cache errors.
- Power and clock-gating fields have sequencing sensitivity in the driver even though the header has no sequencing logic. Misprogramming deep-sleep, register-save, or clock-gating override bits can cause hangs or state loss across power transitions.

## Unresolved Cross-Chunk References

- Complete `MMEA1_DSM_CNTLA` definitions before line 7097 are outside this chunk.
- Earlier file chunks contain the include guard, global generated-header context, MMHUB offset pairing assumptions, and preceding MMEA0/MMEA1 register families.
- Later chunks are needed for `VM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`, `VM_CONTEXT4-15_PAGE_TABLE_END_ADDR_*`, and any remaining VM/MMHUB registers after the page-table end-address series.
- Runtime meaning depends on matching offset macros in the MMHUB 1.0 offset header and on AMDGPU MMHUB/GMC code that applies these masks during VM setup, TLB invalidation, fault handling, and power management.


### chunk_c3c4cac2892c_0005 lines 9534-10249

# Chunk Research: chunk_c3c4cac2892c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 9534-10249

## Scope

This chunk is the final slice of the generated MMHUB 1.0 shift/mask header. It contains C preprocessor register-field constants only: 556 visible `#define` entries plus register/address-block comments and the file-closing `#endif` at line 10249. There are no functions, structs, enums, storage definitions, executable statements, or local preprocessor conditionals other than the closing include guard.

The macro API follows the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these with matching `mm<REGISTER>` offset macros from `mmhub_1_0_offset.h` and common register helpers such as `SOC15_REG_FIELD`, `REG_GET_FIELD`, and `REG_SET_FIELD`.

## APIs And Data Defined

The chunk exports bitfield metadata for the tail of the MMHUB virtual-memory register map:

- VM context page-table end addresses: completes `VM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`, then defines low/high end-address field metadata for contexts 4-15. The low word uses full `LOGICAL_PAGE_NUMBER_LO32` masks, and the high word uses the low 4 bits for `LOGICAL_PAGE_NUMBER_HI4`.
- `mmhub_utcl2_vml2pldec` L2 performance counter controls: `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG` share `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields. `MC_VM_L2_PERFCOUNTER_RSLT_CNTL` selects counters, start/stop triggers, `ENABLE_ANY`, `CLEAR_ALL`, and stop-on-saturate behavior.
- `mmhub_utcl2_vml2prdec` L2 performance counter readback: `MC_VM_L2_PERFCOUNTER_LO` is a full 32-bit low counter; `MC_VM_L2_PERFCOUNTER_HI` splits bits 0-15 as high counter bits and bits 16-31 as `COMPARE_VALUE`.
- `mmhub_utcl2_vmsharedhvdec` hypervisor/shared VM controls: per-VF framebuffer size/offset registers for VF0-VF15; MARC enable, base, relocation, and length fields for four regions; IOMMU enable/performance optimization; PCIe ATS control for PF plus VF0-VF15; and `UTCL2_CGTT_CLK_CTRL` clock-gating timing/override fields.
- `mmhub_utcl2_vmsharedpfdec` physical-function shared VM controls: NB MMIO/TOM/FB offset registers, system aperture default address, steering, shared virtualization reset request bits, memory light-sleep timing, cacheable DRAM and local HBM ranges, APT control, local HBM address lock, and XGMI local-framebuffer region/size controls.
- `mmhub_utcl2_vmsharedvcdec` virtual-client shared VM controls: framebuffer location base/top, AGP top/bottom/base, system aperture low/high addresses, and `MC_VM_MX_L1_TLB_CNTL` fields for L1 TLB enablement, system access mode, unmapped access behavior, advanced driver model, ECO bits, memory type, and ATC enablement.
- ATC L2 performance counter blocks: `ATC_L2_PERFCOUNTER_LO/HI`, `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL`, mirroring the VM L2 performance-counter control/readback pattern but with two ATC counters.
- VG20 MMEA EDC counters: `MMEA0_EDC_CNT_VG20`, `MMEA0_EDC_CNT2_VG20`, `MMEA1_EDC_CNT_VG20`, and `MMEA1_EDC_CNT2_VG20` define 2-bit error-count fields for DRAM, GMI, return-tag, page, I/O, and MAM memory structures.

## Control Flow

There is no runtime control flow in this chunk. Ordering is generated register-map order, moving from VM context-address fields into UTCL2 VM L2 performance counters, shared VM aperture/control registers, ATC performance counters, RAS/EDC fields, and the final XGMI LFB controls before the include guard closes.

The visible constants affect consumer control flow indirectly. Typical consumers include the offset and shift/mask headers, use token-pasting helpers to extract a field mask and shift, then read, write, or decode MMIO registers. For example, `mmhub_v1_0.c` builds RAS field tables with `SOC15_REG_FIELD(MMEA0_EDC_CNT_VG20, DRAMRD_CMDMEM_SEC_COUNT)` and related macros, so the field names and bit positions in this chunk become table data used by later error-count decoding.

## State And Data Effects

This header chunk has no local mutable state and performs no reads or writes. Its constants describe hardware state that is mutable when programmed by the AMDGPU driver:

- VM context end-address fields bound virtual address ranges for VM contexts 3-15.
- L2/ATC performance counter fields select events, configure trigger ranges/modes, clear counters, enable counters, and expose counter/compare readback fields.
- VF framebuffer size/offset, MARC, IOMMU, PCIe ATS, aperture, AGP, FB, DRAM, HBM, LFB, and TLB-control fields describe memory-translation and aperture state for PF, VF, and shared MMHUB paths.
- `MC_SHARED_VIRT_RESET_REQ` describes PF/VF reset request bits, making its field layout sensitive for virtualization flows.
- `MMEA*_EDC*` fields are consumed as RAS counter state. In `mmhub_v1_0.c`, the driver maps these masks/shifts to named correctable, deferred, and uncorrectable error counters, then clears the backing registers through matching offset entries.

The main data effect of a bad definition is not C memory corruption in this header; it is silent hardware misprogramming or mis-decoding by downstream register access code.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h` supplies matching register offsets and `_BASE_IDX` values. Examples in that file include `mmVM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`, `mmMC_VM_L2_PERFCOUNTER0_CFG`, `mmMC_VM_FB_SIZE_OFFSET_VF0`, `mmVM_PCIE_ATS_CNTL`, `mmUTCL2_CGTT_CLK_CTRL`, `mmATC_L2_PERFCOUNTER0_CFG`, `mmMMEA0_EDC_CNT_VG20`, and `mmMC_VM_XGMI_LFB_CNTL`.
- Direct include sites for `mmhub_1_0_sh_mask.h` in this tree are `amdgpu/mmhub_v1_0.c`, `amdgpu/uvd_v7_0.c`, `amdgpu/vce_v4_0.c`, and `display/dc/resource/dce120/dce120_resource.c`.
- `amdgpu/mmhub_v1_0.c` directly consumes this chunk's VG20 EDC field macros in `mmhub_v1_0_ras_fields[]` and the associated EDC counter register list.
- Display hardware-sequencing code refers to `MC_VM_XGMI_LFB_CNTL` through generated register-field tables, including `PF_LFB_REGION` and `PF_MAX_REGION` masks/shifts.
- The macros depend on common AMDGPU/SOC15 helper conventions that derive `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names from field tokens. Macro spelling is therefore part of the API.
- Similar field families appear in GC/GMC/MMHUB headers for other ASIC generations, but this chunk's unprefixed MMHUB 1.0 names and values must remain synchronized with MMHUB 1.0 offsets and consumers.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can preserve, clear, set, or decode the wrong hardware bits while still compiling cleanly.
- The repeated instance families must stay aligned: VM contexts 4-15, VF0-VF15 framebuffer/ATS controls, MARC regions 0-3, MC VM L2 counters 0-7, ATC L2 counters 0-1, and MMEA0/MMEA1 EDC blocks differ mostly by suffix.
- Full-width masks such as `0xFFFFFFFFL` are valid field definitions. Consumers must not assume every macro describes a narrow field.
- The low/high address pairs split logical or physical page numbers across registers. Misusing a low mask on a high register, or vice versa, would corrupt aperture or page-table boundary programming.
- `MC_VM_XGMI_LFB_CNTL` in this MMHUB 1.0 file uses 3-bit masks for `PF_LFB_REGION` and `PF_MAX_REGION` (`0x00000007L` and `0x00000070L`). Other ASIC-local variants use wider masks, so cross-generation substitution is risky.
- RAS EDC fields are 2-bit counters densely packed across the register. A single off-by-two shift in an `MMEA*_EDC*` field would attribute hardware errors to the wrong memory structure or severity.
- `MC_SHARED_VIRT_RESET_REQ`, VF framebuffer sizing, VF ATS enable, MARC read-only/enable, and IOMMU/ATC enable fields are virtualization-sensitive; incorrect masks can affect isolation, reset targeting, or address-translation behavior.
- This file is generated-style hardware contract data. Manual edits can desynchronize it from silicon documentation, the matching offset header, and consumers that rely on token-pasted names.

## Unresolved Cross-Chunk References

- The chunk begins at `VM_CONTEXT3_PAGE_TABLE_END_ADDR_HI32`. The paired `VM_CONTEXT3_PAGE_TABLE_END_ADDR_LO32` heading and its two macros are immediately before the requested range at lines 9531-9533.
- VM context page-table end-address definitions for contexts 0-2 are also before this chunk; this chunk only completes context 3 and covers contexts 4-15.
- The file-level license header and opening include guard (`_mmhub_1_0_SH_MASK_HEADER`) are outside this chunk; only the closing `#endif` is visible at line 10249.
- Absolute MMIO offsets, base indexes, reset defaults, and any register access sequencing are outside this chunk. They require `mmhub_1_0_offset.h`, `mmhub_1_0_default.h`, consumer driver code, or hardware documentation.
- Performance-counter event meanings for `PERF_SEL`, `PERF_SEL_END`, trigger encodings, and `PERF_MODE` values are not defined here.
- MARC, ATS, aperture, HBM, LFB, and virtualization policy semantics are only visible as field names and bit widths in this chunk; valid programming sequences and platform-specific restrictions are cross-chunk/external.

