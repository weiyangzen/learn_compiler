# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3f465d4722a9_0001: lines 1-2468
- chunk_1579d88c4703_0002: lines 2469-4931
- chunk_2dc60073591e_0003: lines 4932-7389
- chunk_a9207e80f6bf_0004: lines 7390-9850
- chunk_1dcd4f629459_0005: lines 9851-10796

## Synthesized Findings

### chunk_3f465d4722a9_0001 lines 1-2468

# Chunk Research: chunk_3f465d4722a9_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 1-2468

## Scope And Purpose

This chunk is the opening portion of an AMDGPU ASIC register shift/mask header for UMC 6.7.0. It does not define executable code; it exports preprocessor constants used by other driver code to pack, extract, test, and update hardware register fields. The visible content consists of the license block, include guard, one MCA status/address block, and repeated UMC channel decode/performance-monitor field definitions.

The exported API surface is entirely macro based. Each register field has a `__SHIFT` macro giving the bit offset and a matching `__MASK` macro giving the field mask. Callers are expected to combine these definitions with register addresses from companion `*_offset.h` headers and with helper macros from the AMDGPU register-access layer.

## Visible Blocks And APIs

- Lines 1-24 contain the AMD copyright/MIT-style permission text and the include guard `_umc_6_7_0_SH_MASK_HEADER`.
- Lines 27-85 define `umc_w_phy_umc0_mca_ip_umc0_mca_map` fields for `MCA_UMC_UMC0_MCUMC_STATUST0` and `MCA_UMC_UMC0_MCUMC_ADDRT0`.
- Lines 88-447 define the channel decode/performance monitor fields for `umc_w_phy_umc0_umcch0_umcchdec`, exposed with the `UMCCH0_0_*` macro prefix.
- Lines 448-807 repeat the same full channel schema for `UMCCH1_0_*`.
- Lines 808-1167 repeat the same full channel schema for `UMCCH2_0_*`.
- Lines 1168-1527 repeat the same full channel schema for `UMCCH3_0_*`.
- Lines 1528-1858 define `UMCCH4_0_*`, but the visible channel 4 schema starts with address decode/hash fields, then `EccErrCntSel`, `EccErrCnt`, and performance-monitor fields; it does not include `UMC_CONFIG`, `EccCtrl`, or `UmcLocalCap` within this chunk.
- Lines 1859-2189 define `UMCCH5_0_*` with the same reduced schema as channel 4 in this chunk.
- Lines 2190-2468 begin `UMCCH6_0_*` and continue through `UMCCH6_0_PerfMonCtr7_Hi`; this channel is incomplete at the chunk boundary.

The MCA status macros expose 64-bit machine-check status fields such as `ErrorCode`, `ErrorCodeExt`, `AddrLsb`, `ErrCoreId`, `Scrub`, `Poison`, `Deferred`, `UECC`, `CECC`, `Transparent`, `SyndV`, `TCC`, `ErrCoreIdVal`, `PCC`, `AddrV`, `MiscV`, `En`, `UC`, `Overflow`, and `Val`. The address register exports `ErrorAddr` and a high-byte `Reserved` field.

The repeated UMC channel macros expose address-decoder and monitor registers:

- `BaseAddrCS0`: chip-select enable and base address.
- `AddrMaskCS01`: chip-select address mask.
- `AddrSelCS01`: bank-bit and row-bit selection.
- `AddrHashBank0` through `AddrHashBank5`: XOR enable plus column/row hash masks.
- `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`: visible for channels 0-3 only in this chunk.
- `EccErrCntSel` and `EccErrCnt`: ECC counter selection/interrupt/count controls.
- `PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi`: global monitor control and clock counter fields.
- `PerfMonCtl1` through `PerfMonCtl8`: event selection and filters such as read/write mask, priority mask, request size, bank select, virtual channel select, subchannel mask, and enable.
- `PerfMonCtrN_Lo` and `PerfMonCtrN_Hi`: low/high counter data, overflow, threshold-count enable, and threshold-count fields.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow is limited to the include guard, which prevents duplicate macro definitions when the header is included more than once.

Semantically, downstream control flow appears in consumers that read/write UMC registers. Those consumers will typically:

1. Read a 32-bit or 64-bit register value from a hardware register address.
2. Apply a `*_MASK` macro to isolate a field.
3. Shift by the corresponding `*_SHIFT` macro to decode the value, or shift and mask a new value before writing.

This header is therefore a dependency for bitfield interpretation, not an owner of the hardware access sequence.

## State And Data Model

The chunk encodes a static data model for UMC 6.7.0 register layouts. The state represented is hardware state, not C storage:

- MCA machine-check status state is represented by 64-bit masks ending in `L`, including high-bit masks such as `0x8000000000000000L`.
- Channel address-decode state maps chip-select enable/base, address mask, bank-bit selection, row selection, and address hash XOR fields.
- ECC state covers enable/fatal/poison controls for channels 0-3 and ECC error counter selection/count fields for all complete channels visible in the chunk.
- Performance state covers global monitor enable/reset/clocking and per-counter event/filter/threshold/overflow/data fields.

The repeated channel prefixes are part of the API contract. Code that forms macro names from a channel index cannot do so dynamically in C; it must use explicit macro names or generated tables elsewhere.

## Dependencies And Integration Points

This header depends only on the C preprocessor and integer literal semantics. It has no includes and no direct symbol references to other files.

Practical integration is with nearby generated AMDGPU ASIC register headers under `drivers/gpu/drm/amd/include/asic_reg/umc/`, especially companion headers that provide register offsets or base addresses. Consumers in UMC, memory-error handling, RAS, and performance-monitor code are expected to include this header or a larger ASIC include umbrella to access these bitfield definitions.

The suffix and naming convention are important:

- `*_SH_MASK_HEADER` include guard identifies the file as a shift/mask header.
- `MCA_UMC_UMC0_*` names are for the MCA map.
- `UMCCH<n>_0_*` names identify UMC channel decode blocks for UMC instance 0.
- `__SHIFT` values are bit offsets; `__MASK` values are already shifted masks.

## Risks And Edge Cases

- The masks use `L` suffixes, including 64-bit constants in the MCA block. On architectures where `long` is 32-bit this can be fragile, but the Linux kernel targets and compiler behavior for these generated AMD headers normally make such constants usable in context. Consumers should still avoid narrowing these masks into 32-bit temporaries for MCA status fields.
- Channels 0-3 include `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`; channels 4-6 in this chunk do not show those macros. This may reflect real hardware layout differences, omitted generated registers, or definitions appearing outside the current line range. Consumers must not assume every `UMCCH<n>_0` prefix has the same register set without checking the full file.
- The chunk is highly repetitive generated data. Manual edits are error-prone because one incorrect mask/shift can silently corrupt hardware decoding.
- Some fields are named reserved (`RESERV*`, `Reserved`). Consumers should avoid treating those as stable public control fields even though masks exist.
- The chunk boundary cuts through the `UMCCH6_0` block. Any report or merged analysis must avoid treating channel 6 as complete based only on this chunk.

## Unresolved Cross-Chunk References

- The include guard opened at line 23 is not closed in this chunk; the closing `#endif` must appear in a later chunk.
- `UMCCH6_0_PerfMonCtl7` and `UMCCH6_0_PerfMonCtr7_Hi` are visible at the end of the chunk, but the likely continuation of channel 6, including the rest of counter 7, counter 8, and any following channel blocks, is outside this range.
- The full source file has more than this chunk's 2,468 lines, so later chunks are needed to determine whether channels beyond 6 are present and whether the reduced channel schema for channels 4+ continues consistently.
- This file supplies only bitfield shifts/masks. The actual register addresses, access helpers, and semantic users are external to this chunk and must be researched in companion headers and driver source.


### chunk_1579d88c4703_0002 lines 2469-4931

# Chunk Research: chunk_1579d88c4703_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 2469-4931

## Scope

This chunk is part of a generated AMDGPU UMC 6.7.0 register shift/mask header. It contains no executable functions, types, storage, includes, or conditional logic. Its API surface is a set of preprocessor constants naming bit positions (`__SHIFT`) and bit masks (`_MASK`) for UMC channel decode, ECC counter, and performance-monitor registers.

The range starts in the middle of `UMCCH6_0_PerfMonCtl7`: only the `Enable` shift and all masks for that control register are visible, while the earlier field shifts are in the previous chunk. The range ends in the middle of `UMCCH6_1_PerfMonCtrClk_Hi`: only the `Data` shift is visible, while the `Overflow` shift and masks continue in the next chunk.

## API Inventory

The visible API consists of 2,154 `#define` constants: 1,074 shift constants and 1,080 mask constants. They are mechanically named as:

- `UMCCH<channel>_<umc>_<Register>__<Field>__SHIFT`
- `UMCCH<channel>_<umc>_<Register>__<Field>_MASK`

The chunk covers these address-block regions:

- Tail of `umc_w_phy_umc0_umcch6_umcchdec`: partial `UMCCH6_0` performance-monitor counter 7 and counter 8 definitions.
- Complete `umc_w_phy_umc0_umcch7_umcchdec`: `UMCCH7_0` base address, address mask/select/hash, ECC counter, clock performance counter, and performance counters 1 through 8.
- Complete `umc_w_phy_umc1_umcch0_umcchdec` through `umc_w_phy_umc1_umcch5_umcchdec`: `UMCCH0_1` through `UMCCH5_1` each define the same register families as `UMCCH7_0`.
- Beginning of `umc_w_phy_umc1_umcch6_umcchdec`: `UMCCH6_1` base address, address mask/select/hash, ECC counter, performance-monitor clock control, `PerfMonCtrClk_Lo`, and the first `PerfMonCtrClk_Hi` field.

Each complete channel block in this range has 290 macros. The partial boundary blocks have 45 visible `UMCCH6_0` macros and 79 visible `UMCCH6_1` macros.

## Register Families And Fields

Address decode registers:

- `BaseAddrCS0` exposes `CSEnable` at bit 0 and `BaseAddr` over bits 31:1.
- `AddrMaskCS01` exposes `AddrMask` over bits 31:1.
- `AddrSelCS01` maps bank and row address selection fields: `BankBit0` through `BankBit3` use 4-bit nibbles, `BankBit4` uses bits 20:16, and `RowLo`/`RowHi` use the top byte nibbles.
- `AddrHashBank0` through `AddrHashBank5` repeat `XorEnable`, `ColXor`, and `RowXor` fields for bank hash configuration.

ECC counter registers:

- `EccErrCntSel` selects chip-select/error counting source with `EccErrCntCsSel`, `EccErrInt`, and `EccErrCntEn`.
- `EccErrCnt` exposes a 16-bit `EccErrCnt` value.

Performance-monitor control and counter registers:

- `PerfMonCtlClk` controls the global performance monitor clock/reset path with `GlblResetMsk`, `ClkGate`, `GlblReset`, `GlblMonEn`, `NumCounters`, and `CtrClkEn`.
- `PerfMonCtrClk_Lo` and `PerfMonCtrClk_Hi` expose the clock counter data path. The high register includes `Data` and, outside the final visible line for `UMCCH6_1`, `Overflow`.
- `PerfMonCtl1` through `PerfMonCtl8` select monitored events and filters with `EventSelect`, `RdWrMask`, `PriorityMask`, `ReqSizeMask`, `BankSel`, `VCSel`, `SubChanMask`, and `Enable`.
- `PerfMonCtrN_Lo` exposes a 32-bit low data word.
- `PerfMonCtrN_Hi` exposes high `Data`, `Overflow`, threshold-count enable, and threshold-count fields.

## Control Flow

There is no C runtime control flow in this chunk. Consumers use the macros when composing register reads, writes, or read-modify-write operations against UMC hardware registers elsewhere in the driver.

The implicit flow is hardware-oriented:

- Address decode fields configure or describe chip-select base/mask selection and bank/row/hash mapping.
- ECC selector fields choose which chip-select/error class feeds the counter, then the counter register reports accumulated ECC events.
- Performance-monitor control fields enable counters, choose event/filter criteria, reset or gate the monitor clock, and expose counter data plus overflow/threshold state.

This header does not define accessors, sequencing rules, locking, or reset ordering. Those behaviors are owned by AMDGPU UMC code that includes this register ABI.

## State And Data Model

The chunk defines no mutable software state. It models hardware register state as fixed 32-bit bitfield positions. State-bearing fields include address base/mask bits, bank/row select bits, per-bank hash XOR masks, ECC count source/enable bits, performance monitor enable/filter bits, raw counter data, overflow flags, and threshold counter fields.

The masks are all integer constants with an `L` suffix and are intended to be combined with shift constants by caller-side helpers. The macros do not encode values themselves and do not validate that supplied values fit, are legal for the ASIC, or preserve reserved bits.

## Dependencies

This chunk depends on surrounding generated AMDGPU register headers for the matching register offset/address constants. The `_sh_mask.h` file supplies bit positions only; actual MMIO register addresses are typically in companion `*_d.h` headers or earlier/later sections of the same generated include set.

The complete semantic API also depends on adjacent chunks of this same source file:

- Earlier lines define the start of `UMCCH6_0_PerfMonCtl7` and prior `UMCCH6_0` register families.
- Later lines complete `UMCCH6_1_PerfMonCtrClk_Hi` and continue through the remaining `UMCCH6_1` and later channel blocks.

External consumers are AMDGPU UMC and RAS/performance-monitoring code that perform register accesses using these constants. No such consumers are visible in this chunk.

## Risks

- Boundary incompleteness is significant: this chunk alone cannot document complete `UMCCH6_0_PerfMonCtl7` or `UMCCH6_1_PerfMonCtrClk_Hi` definitions.
- The file is highly repetitive and likely generated. A single generator, copy/paste, or naming error could affect many channels while appearing visually correct.
- Shift/mask pairs are not type-safe. Callers can apply a mask with the wrong channel or register name and still compile if the macro exists.
- Masks silently define truncation boundaries. If helper code shifts or masks in the wrong order, reserved bits may be cleared or unintended field bits may be set.
- Hardware semantics such as counter reset behavior, overflow clearing, threshold enable encoding, and ECC interrupt selection are not represented by these constants.
- The `L` suffix type width is compiler-target dependent, though Linux builds normally provide an environment where these 32-bit register masks are usable as intended.

## Unresolved Cross-Chunk References

- `UMCCH6_0_PerfMonCtl7` starts before line 2469, so its `EventSelect`, `RdWrMask`, `PriorityMask`, `ReqSizeMask`, `BankSel`, `VCSel`, and `SubChanMask` shifts must be taken from the previous chunk.
- The full `UMCCH6_0` channel block, including address decode, ECC, clock counter, and earlier performance counters, is outside this range.
- `UMCCH6_1_PerfMonCtrClk_Hi` continues after line 4931 with `Overflow` and masks, and the `UMCCH6_1_PerfMonCtl1` through later counter definitions are in the next chunk.
- Register offset definitions and any field-value enumerations are not present here; consumers must resolve them from companion generated headers and AMDGPU UMC implementation files.
- Runtime access ordering, locking, and hardware errata handling are not visible in this generated mask header.


### chunk_2dc60073591e_0003 lines 4932-7389

# Chunk Research: chunk_2dc60073591e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 4932-7389

## Scope

This chunk is a middle slice of the generated AMDGPU UMC 6.7.0 shift/mask header. It contains C preprocessor constants for register bitfield positions and masks under the UMC channel prefixes `UMCCH6_1`, `UMCCH7_1`, `UMCCH0_2`, `UMCCH1_2`, `UMCCH2_2`, `UMCCH3_2`, `UMCCH4_2`, and the beginning of `UMCCH5_2`.

The range is data-only header content. It defines no functions, structs, enums, storage objects, or executable statements. It contains 2,156 visible `#define` lines: 1,078 `__SHIFT` constants and 1,078 `_MASK` constants. The range starts inside `UMCCH6_1_PerfMonCtrClk_Hi` and ends inside `UMCCH5_2_PerfMonCtr5_Hi`, so both edge register groups are partial.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU register helpers. Macro names follow:

- `<register>__<field>__SHIFT` for the bit position.
- `<register>__<field>_MASK` for the raw bit mask.

Visible complete or partial channel sections:

- `UMCCH6_1` lines 4932-5166: tail of the UMC instance 1 channel 6 block. The chunk starts with `PerfMonCtrClk_Hi` overflow/data masks, then defines performance monitor control/counter fields for counters 1-8.
- `UMCCH7_1` lines 5170-5497: complete visible channel decode and performance-monitor block for UMC instance 1 channel 7.
- `UMCCH0_2` through `UMCCH4_2` lines 5501-7152: complete visible channel decode and performance-monitor blocks for UMC instance 2 channels 0-4.
- `UMCCH5_2` lines 7156-7389: beginning of UMC instance 2 channel 5 through the first field of `PerfMonCtr5_Hi`; the rest of that register and later counters continue after this chunk.

The repeated per-channel schema includes:

- `BaseAddrCS0`: chip-select enable and base-address fields.
- `AddrMaskCS01`: address-mask field.
- `AddrSelCS01`: bank-bit and row-bit selector fields.
- `AddrHashBank0` through `AddrHashBank5`: XOR-enable, column-XOR, and row-XOR address hashing fields.
- `EccErrCntSel` and `EccErrCnt`: ECC error count chip-select selector, interrupt bits, enable bit, and count field.
- `PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi`: global performance-monitor clock/reset/enable state and clock counter fields.
- `PerfMonCtl1` through `PerfMonCtl8`: performance event select, read/write mask, priority mask, request-size mask, bank select, VC select, subchannel mask, and enable fields.
- `PerfMonCtr*_Lo` and `PerfMonCtr*_Hi`: low/high performance counter data, overflow, threshold-count enable, and threshold-count fields.

Common masks are repeated across instances: 32-bit counter low data uses `0xFFFFFFFFL`, high counter data uses `0x0000FFFFL`, overflow uses `0x00010000L`, threshold enable uses `0x000C0000L`, and threshold count uses `0xFFF00000L`. Address hash fields repeat `XorEnable`, `ColXor`, and `RowXor` at bit positions `0x0`, `0x1`, and `0xe` with masks `0x00000001L`, `0x00003FFEL`, and `0xFFFFC000L`.

## Control Flow

There is no local runtime control flow. The chunk affects control flow indirectly through macro expansion in AMDGPU driver code:

1. A consumer includes `umc_6_7_0_offset.h` and this `umc_6_7_0_sh_mask.h`.
2. Register helpers such as `REG_GET_FIELD` or `REG_SET_FIELD` paste the register and field names into the `__SHIFT` and `_MASK` macro names.
3. The offset header supplies the register address, while this header supplies field extraction/insertion metadata.
4. Runtime code reads or writes MMIO/MCA/UMC state and uses these constants to isolate fields such as ECC error counts, status bits, address hash selectors, or performance counter fields.

In the visible repository consumers, `amdgpu/umc_v6_7.c` and `amdgpu/amdgpu_mca.c` include this header. The most direct currently visible usage is around MCA/UMC status and ECC field extraction; this chunk's channel-specific ECC and performance-monitor fields are available to the same register helper machinery even where this exact slice is not directly named in the searched call sites.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware register layouts for UMC memory-controller channel decode, ECC counting, address hashing, and performance monitoring.

State affected by consumers includes:

- UMC chip-select base and mask decoding through `BaseAddrCS0` and `AddrMaskCS01`.
- Physical-address decode and hashing interpretation through `AddrSelCS01` and `AddrHashBank*` fields.
- ECC error count selection and counter reads through `EccErrCntSel` and `EccErrCnt`.
- Performance monitor clock/global enable/reset state through `PerfMonCtlClk`.
- Per-counter event selection, filters, enable bits, overflow flags, and threshold counters through `PerfMonCtl*` and `PerfMonCtr*`.

The numeric constants are compile-time data, but incorrect values would change runtime behavior because field extraction, field insertion, and MMIO register interpretation would target the wrong bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h` is the matching address/offset header. This chunk only defines bit positions and masks; register addresses and `BASE_IDX` values live there.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c` includes this header for UMC 6.7 RAS/ECC handling and address conversion.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c` includes this header for MCA error classification and reset helpers.
- AMDGPU macro helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `SOC15_REG_OFFSET`, `RREG64_PCIE`, and `WREG64_PCIE` are external to this chunk and provide the actual read/modify/write behavior.
- The complete UMC 6.7.0 register contract depends on neighboring generated UMC register headers and earlier/later chunks of this same file, including MCA status/address field definitions outside this requested range.

## Risks And Invariants

- The primary invariant is exact generated hardware-map fidelity. A one-bit error in a `__SHIFT` or `_MASK` value can silently misread or corrupt hardware register fields.
- Macro spelling is part of the API. Token-pasting helpers require exact register and field names such as `UMCCH0_2_EccErrCntSel__EccErrCntCsSel_MASK`; renaming or changing suffix structure breaks compilation or field access.
- Each field normally has a matching `__SHIFT` and `_MASK` macro. Chunk-local validation must account for boundary splits: `UMCCH6_1_PerfMonCtrClk_Hi__Data__SHIFT` is just before the chunk, while most of `UMCCH5_2_PerfMonCtr5_Hi` is just after it.
- The repeated channel blocks are intentionally near-identical but instance/channel prefixes are not interchangeable. Copying values under the wrong prefix can compile while causing consumers to interpret a different hardware channel.
- Masks use `L`-suffixed constants, including high-bit values such as `0x80000000L`. Consumers should preserve the existing type convention to avoid signedness or width churn in generated headers.
- Address-decode and hash fields are particularly sensitive because they feed memory error address interpretation. Misinterpreting `AddrSelCS01` or `AddrHashBank*` fields can produce wrong physical-address reconstruction for RAS flows.
- Performance monitor fields are regular and repetitive, so automated regeneration or review should check all counters 1-8 as a group and should not assume only counter 1 is meaningful.

## Unresolved Cross-Chunk References

- Lines before 4932 contain the include guard, global earlier UMC channel blocks, and the start of `UMCCH6_1_PerfMonCtrClk_Hi`; this chunk lacks that register's `Data__SHIFT` line.
- Lines after 7389 contain the remainder of `UMCCH5_2_PerfMonCtr5_Hi`, later `UMCCH5_2` performance counters, remaining UMC instance/channel blocks, and the closing include guard.
- The matching offset definitions for visible registers are outside this chunk in `umc_6_7_0_offset.h`; absolute register addresses cannot be reconstructed from this report alone.
- The runtime meaning of some fields, especially performance event IDs, request-size encodings, VC selection, and address-hash policy, depends on hardware documentation or generated register databases not present in this slice.
- Direct usage of this exact channel range is not fully visible from the macros alone because consumers often use base register names, offsets, loops, and helper macros rather than naming every generated channel-specific field.


### chunk_a9207e80f6bf_0004 lines 7390-9850

# Chunk Research: chunk_a9207e80f6bf_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`  
Line range: 7390-9850

## Scope

This chunk is a generated AMDGPU UMC 6.7.0 register shift/mask header segment. It contains only C preprocessor macro definitions and register-block comments; there are no functions, structs, enums, executable statements, or direct include directives in this slice.

The visible macro API exposes bit shifts and bit masks for UMC channel decode registers, ECC error count registers, and performance monitor registers. The range starts in the middle of `UMCCH5_2` performance counter high-register fields, covers full channel decode/perf-monitor macro sets for `UMCCH6_2`, `UMCCH7_2`, `UMCCH0_3`, `UMCCH1_3`, `UMCCH2_3`, `UMCCH3_3`, and `UMCCH4_3`, then ends inside the early address-hash definitions for `UMCCH5_3`.

## APIs and Macro Families

The public surface is the macro namespace itself. Consumers include this header to construct, mask, or decode 32-bit MMIO register values for UMC instances/channels. Macro names follow:

`UMCCH<channel>_<umc_instance>_<RegisterName>__<FieldName>__SHIFT`  
`UMCCH<channel>_<umc_instance>_<RegisterName>__<FieldName>_MASK`

Visible address blocks:

- `umc_w_phy_umc2_umcch6_umcchdec`: full `UMCCH6_2` block begins at line 7486.
- `umc_w_phy_umc2_umcch7_umcchdec`: full `UMCCH7_2` block begins at line 7817.
- `umc_w_phy_umc3_umcch0_umcchdec`: full `UMCCH0_3` block begins at line 8148.
- `umc_w_phy_umc3_umcch1_umcchdec`: full `UMCCH1_3` block begins at line 8479.
- `umc_w_phy_umc3_umcch2_umcchdec`: full `UMCCH2_3` block begins at line 8810.
- `umc_w_phy_umc3_umcch3_umcchdec`: full `UMCCH3_3` block begins at line 9141.
- `umc_w_phy_umc3_umcch4_umcchdec`: full `UMCCH4_3` block begins at line 9472.
- `umc_w_phy_umc3_umcch5_umcchdec`: partial `UMCCH5_3` block begins at line 9803 and continues beyond this chunk.

Repeated register families in the full blocks:

- `BaseAddrCS0`: `CSEnable` at bit 0 and `BaseAddr` covering bits 1-31.
- `AddrMaskCS01`: `AddrMask` covering bits 1-31.
- `AddrSelCS01`: bank-bit selectors and row selectors, with `BankBit0..3` using 4-bit fields, `BankBit4` using a 5-bit field, and `RowLo`/`RowHi` occupying the top byte nibbles.
- `AddrHashBank0..5`: each bank hash register has `XorEnable`, `ColXor`, and `RowXor` fields.
- `EccErrCntSel` and `EccErrCnt`: select/count ECC errors by chip-select and interrupt/count enable bits.
- `PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi`: global performance monitor clock/control and clock counter fields.
- `PerfMonCtl1..8`, `PerfMonCtr1..8_Lo`, and `PerfMonCtr1..8_Hi`: eight per-channel programmable performance counters, each with event selection/filtering, low 32-bit data, and high data/overflow/threshold fields.

The chunk also includes the tail of `UMCCH5_2_PerfMonCtr5_Hi` and the `UMCCH5_2` performance monitor control/counter sets for counters 6-8 at lines 7390-7483. Those depend on the preceding chunk for the earlier `UMCCH5_2` address decode and counters 1-5 definitions.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is source ordering:

1. Finish a partial `UMCCH5_2` performance monitor section.
2. Emit complete, repeated macro groups for channel 6 and channel 7 of UMC instance 2.
3. Emit complete, repeated macro groups for channels 0-4 of UMC instance 3.
4. Start channel 5 of UMC instance 3 and stop after `UMCCH5_3_AddrHashBank3__ColXor__SHIFT`.

At compile time, downstream driver code may combine these macros with register offsets from companion headers to perform read/modify/write operations. This chunk itself has no branches, loops, side effects, or initialization sequence.

## State and Data Model

The represented state is hardware register bit layout:

- Address decode state: chip-select enable/base address, address masks, bank/row selector mapping, and bank hash XOR configuration.
- ECC state: selected chip-select for ECC error counting, ECC interrupt selector bits, counter enable, and a 16-bit ECC error count field.
- Performance monitor state: global reset mask and enable bits, counter clock enable, clock-counter data/overflow, event selection, read/write/priority/request-size filters, bank/VC/subchannel filters, per-counter enable bits, data fields, overflow bits, and threshold-count fields.

All masks are 32-bit constants with an `L` suffix. Shifts are small hexadecimal integer constants. The macros do not store mutable software state; they encode the hardware ABI expected by AMDGPU UMC code.

## Dependencies and Integration

This file depends on the wider generated ASIC register header set:

- Companion address headers provide register offsets for names matching these shift/mask macros.
- Driver code elsewhere is expected to use local register helper macros or MMIO helpers to apply `*_MASK` and `*_SHIFT` values.
- The macro names must remain synchronized with generated register definitions for UMC 6.7.0. The repetition across channels suggests automated generation from a hardware register database.

No local `#include` or C symbol dependency appears in this slice. Dependencies are therefore semantic: naming consistency, bit-position correctness, and matching channel/UMC-instance topology.

## Risks

- Off-by-one or copied mask/shift mistakes would silently corrupt MMIO bitfield access. Because the file is macro-only, normal type checking cannot catch a mask assigned to the wrong field or channel.
- The chunk is highly repetitive. Manual edits are risky because a single inconsistent `UMCCHx_y` prefix, field width, or mask can affect only one channel while nearby channels appear correct.
- Consumers must not infer register offsets from these macros. These macros describe fields only; using them without the matching offset definitions would be incomplete.
- The `L` suffix assumes the usual kernel C integer environment. Most constants are 32-bit masks, but sign and promotion behavior can still matter if external code stores them in signed types.
- Partial chunk boundaries can hide paired definitions. This range starts after some `UMCCH5_2` definitions and ends before the rest of `UMCCH5_3`; validating completeness requires adjacent chunks.

## Unresolved Cross-Chunk References

- `UMCCH5_2` is incomplete at the start. Lines before 7390 should contain the address decode, ECC, clock control, and earlier performance monitor definitions for this channel, plus the start of `UMCCH5_2_PerfMonCtr5_Hi`.
- `UMCCH5_3` is incomplete at the end. Lines after 9850 should contain the rest of `AddrHashBank3`, `AddrHashBank4..5`, ECC fields, and performance monitor fields for this channel.
- Whole-file context is needed to confirm the complete UMC topology, neighboring `umc2` channels before `UMCCH5_2`, and channels after `UMCCH5_3`.
- Downstream use sites are outside this header. This chunk does not show which UMC routines consume the perf monitor, ECC, or address decode macros, so behavioral impact must be inferred from macro names and register layout only.


### chunk_1dcd4f629459_0005 lines 9851-10796

# Chunk Research: chunk_1dcd4f629459_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 9851-10796

## Scope

This chunk is the tail slice of the generated AMD UMC 6.7.0 shift/mask register-field header. It contains only C preprocessor constants for hardware register bitfields; it defines no functions, structs, enums, runtime data, or executable control flow.

The range starts in the `UMCCH5_3_AddrHashBank3` group after its shift definitions, continues through the remainder of the `UMCCH5_3` channel-decoder fields, then covers complete generated channel-decoder blocks for `UMCCH6_3` and `UMCCH7_3`. It ends at the file's closing `#endif`. The visible range has 830 `#define` lines: 414 shift constants and 416 mask constants. The shift/mask count mismatch comes from the chunk starting inside `UMCCH5_3_AddrHashBank3`, where only masks are visible.

## APIs And Data Defined

The public API surface is macro-only. Each field uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; consumers pass register and field tokens to helper macros such as `REG_GET_FIELD` or `REG_SET_FIELD`, which paste those tokens into the constants defined here.

Visible register-field families:

- `UMCCH5_3_AddrHashBank3` fragment plus complete `UMCCH5_3_AddrHashBank4` and `UMCCH5_3_AddrHashBank5`: address-hash configuration fields `XorEnable`, `ColXor`, and `RowXor`.
- Complete `UMCCH6_3` and `UMCCH7_3` channel-decoder address fields: `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, and `AddrHashBank0` through `AddrHashBank5`.
- `EccErrCntSel` for channels 5, 6, and 7: chip-select selection, ECC error interrupt state/type bits, and error-count enable.
- `EccErrCnt` for channels 5, 6, and 7: 16-bit ECC error counter extraction.
- `PerfMonCtlClk` for channels 5, 6, and 7: global reset mask, clock gate, global reset, global monitor enable, number of counters, and counter clock enable fields.
- `PerfMonCtrClk_Lo` and `PerfMonCtrClk_Hi`: low 32-bit clock counter data, high 16-bit data, and overflow bit.
- `PerfMonCtl1` through `PerfMonCtl8` for channels 5, 6, and 7: event select, read/write mask, priority mask, request-size mask, bank select, VC select, subchannel mask, and enable fields.
- `PerfMonCtr1_Lo` through `PerfMonCtr8_Lo`: 32-bit low data words for each performance counter.
- `PerfMonCtr1_Hi` through `PerfMonCtr8_Hi`: high 16-bit data, overflow, threshold-count enable, and threshold-count fields for each performance counter.

The complete `UMCCH6_3` block is marked by `addressBlock: umc_w_phy_umc3_umcch6_umcchdec`; the complete `UMCCH7_3` block is marked by `addressBlock: umc_w_phy_umc3_umcch7_umcchdec`. The visible `UMCCH5_3` lines belong to the preceding `umc_w_phy_umc3_umcch5_umcchdec` address block, whose block comment starts before this range.

## Control Flow

There is no direct runtime control flow in this header slice. Its constants influence execution only when included by AMDGPU code that reads or writes UMC registers:

1. UMC code includes `umc_6_7_0_offset.h` for register addresses and this `umc_6_7_0_sh_mask.h` file for field positions.
2. Register helper macros compute an MMIO address from a `regUMCCH*_3_*` offset macro or from a base register plus a per-channel offset.
3. Field helper macros use this chunk's `__SHIFT` and `_MASK` constants to insert or extract bitfield values.
4. The resulting MMIO access configures address hashing, selects and reads ECC counters, enables or resets performance monitoring, or decodes counter/status fields.

The direct include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c`. The visible runtime code mostly uses the `UMCCH0_0` field names with computed per-channel offsets, so this chunk's `UMCCH5_3` through `UMCCH7_3` aliases may be used by token-pasted generated paths, diagnostics, future consumers, or as complete generated metadata rather than by the current loop body directly.

## State And Data Effects

The chunk itself has no storage and mutates no state. It is compile-time metadata for hardware state.

Consumer reads and writes can affect or observe:

- UMC channel address decoding and hashing state through base-address, address-mask, address-select, and address-hash-bank fields.
- ECC reporting state through `EccErrCntSel` and `EccErrCnt`; writes can select a chip-select counter and enable counting, while reads extract the 16-bit count.
- UMC performance-monitor control state through clock gating, global reset, global monitor enable, per-counter enable, and event/filter selection fields.
- Performance-monitor counter state through low/high data words, overflow bits, threshold-count enable fields, and threshold-count values.

Most field groups repeat with identical bit layouts across channels 5, 6, and 7. The register address, not the field mask, distinguishes the physical channel instance.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`. This chunk supplies bit positions only; the offset header supplies `regUMCCH5_3_*`, `regUMCCH6_3_*`, and `regUMCCH7_3_*` MMIO offsets and `_BASE_IDX` macros.
- The visible paired offset blocks place `UMCCH5_3` at base address `0x751000`, `UMCCH6_3` at `0x752000`, and `UMCCH7_3` at `0x753000`, with register offsets such as `regUMCCH6_3_EccErrCntSel` and `regUMCCH7_3_PerfMonCtl8`.
- Runtime access depends on AMDGPU register helper macros and functions outside this chunk, including `SOC15_REG_OFFSET`, `RREG32_PCIE`, `WREG32_PCIE`, `RREG64_PCIE`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- `umc_v6_7.c` computes per-channel register offsets using `adev->umc.channel_offs`, `UMC_V6_7_INST_DIST`, UMC instance count, and channel instance count. That mapping is related to, but not fully represented by, the generated instance-specific names in this chunk.
- Hardware meanings beyond field names, such as allowed perfmon event IDs, read/write side effects, reset values, and reserved encodings, require the generated register database or ASIC documentation.

## Risks And Invariants

- Numeric masks and shifts are hardware ABI data. A one-bit change can silently program the wrong UMC field while preserving successful compilation.
- Shift and mask pairs must remain consistent. For example, `AddrHashBank*` uses bit 0 for `XorEnable`, bits 1-13 for `ColXor`, and bits 14-31 for `RowXor`; perfmon control fields pack several filters and the enable bit into one 32-bit register.
- Macro spelling is part of the API because helper macros often paste register and field tokens. Renaming `UMCCH7_3_PerfMonCtl8__SubChanMask_MASK` or similar constants breaks consumers even if the numeric value is unchanged.
- Repeated channel layouts are intentional. Copying a mask from one channel to another is safe only when the generator's repeated layout is authoritative; copying offset values would not be safe because each channel has a different address block.
- ECC counter fields are stateful hardware controls. Incorrect `EccErrCntCsSel` or `EccErrCntEn` handling can count the wrong chip select, miss errors, or report misleading RAS data.
- Performance-monitor fields include reset, clock gate, enable, overflow, and threshold-related bits. Treating those as passive status fields can reset counters, stop counting, or clear/alter diagnostic state depending on hardware semantics.
- Chunk-local validation must account for the boundary: `UMCCH5_3_AddrHashBank3` is incomplete in this range, while `UMCCH6_3` and `UMCCH7_3` are complete.

## Unresolved Cross-Chunk References

- Lines before 9851 contain the start of the `UMCCH5_3` address block, including `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, `AddrHashBank0` through `AddrHashBank2`, and the missing shift definitions for `UMCCH5_3_AddrHashBank3`.
- Earlier chunks in the same file define `UMCCH0_0` fields that current `umc_v6_7.c` visibly uses with computed channel offsets; the relationship between those loop-based accesses and the explicit `UMCCH5_3` through `UMCCH7_3` aliases is not fully resolved from this chunk alone.
- The matching `umc_6_7_0_offset.h` file is required to resolve concrete MMIO addresses and base indices for every register named here.
- Runtime policy for ECC error counting, reset, RAS reporting, channel hashing, and channel-index remapping is outside this header and mostly lives in `umc_v6_7.c`, `amdgpu_mca.c`, and UMC/RAS helper code.
- Perfmon event encodings, counter threshold behavior, overflow clear semantics, and access types are not documented in this generated shift/mask slice.

