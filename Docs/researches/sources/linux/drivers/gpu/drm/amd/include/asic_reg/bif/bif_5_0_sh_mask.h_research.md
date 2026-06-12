# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7b3e5ff96781_0001: lines 1-4614
- chunk_b04f8970c2a5_0002: lines 4615-8565
- chunk_664efdbc59d1_0003: lines 8566-11496

## Synthesized Findings

### chunk_7b3e5ff96781_0001 lines 1-4614

# Chunk Research: chunk_7b3e5ff96781_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`
Line range: 1-4614

## Scope and Role

This chunk is the first 4,614 lines of an AMDGPU generated BIF 5.0 shift/mask header. It contains the license banner, include guard, and 4,589 preprocessor constants. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The visible API is a register-bitfield macro surface. Each register field is normally exported as a pair:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers combine these constants with register-address macros from companion headers and with read/modify/write helper code elsewhere. The chunk covers BIF base registers, power and reset controls, doorbell and flush controls, GPU IOV and SR-IOV-related config fields, PCI/PCIe capability fields, internal PCIe wrapper/control/debug/performance fields, soft-reset controls, lane/PHY controls, and the beginning of PB0 PLL override/status fields.

## Visible APIs and Register-Map Surface

- Lines 24-26 establish the `BIF_5_0_SH_MASK_H` include guard. The matching `#endif` is outside this chunk at the end of the full header.
- Early BIF/MMIO access and configuration fields include `MM_INDEX`, `MM_INDEX_HI`, `MM_DATA`, `BIF_MM_INDACCESS_CNTL`, `BIF_DOORBELL_APER_EN`, `BUS_CNTL`, `CONFIG_CNTL`, `CONFIG_MEMSIZE`, aperture sizing, scratch registers, RLC interrupt controls, BME status, atomic error logging, reset enable fields, and config-register routing controls.
- Debug, credit, interrupt, and coherency fields include `HW_DEBUG`, `MASTER_CREDIT_CNTL`, `SLAVE_REQ_CREDIT_CNTL`, `BX_RESET_CNTL`, `INTERRUPT_CNTL`, `BIF_DEBUG_CNTL`, `BIF_DEBUG_MUX`, `BIF_DEBUG_OUT`, and HDP memory/register coherency flush controls.
- BIF doorbell, XDMA, peer, bus-number, hang-protection, and performance groups define fields for aperture enable/bounds, doorbell monitor/interrupt/loopback behavior, FB read/write enable, bus/devfn matching, pending transaction status, BIF performance counters, HDP flush request/done bits for CP0-CP9 and SDMA0-1, and per-slave hang errors.
- BACO and VDDGFX groups expose power-isolation and power-off control/status: `BACO_CNTL`, `BF_ANA_ISO_CNTL`, `MEM_TYPE_CNTL`, `BACO_CNTL_MISC`, `SMU_BIF_VDDGFX_PWR_STATUS`, `BIF_VDDGFX_GFX0` through `GFX5`, reserved VDDGFX regions, and `BIF_VDDGFX_FB_CMP`.
- SMU and doorbell global-aperture fields include `BIF_SMU_INDEX`, `BIF_SMU_DATA`, and `BIF_DOORBELL_GBLAPER1/2_*`.
- Garlic and HDP flush/remap fields cover `GARLIC_FLUSH_CNTL`, eight start/end address pairs, `GARLIC_FLUSH_REQ`, `GPU_GARLIC_FLUSH_REQ/DONE` for CP0-CP9 and SDMA0-3, and remapped HDP flush addresses.
- BIOS scratch, BIF ring-buffer, and mailbox fields cover `BIOS_SCRATCH_0` through `15`, `BIF_RB_CNTL`, base/read/write pointers, writeback address fields, four transmit and receive mailbox DWORDs, mailbox valid/ack controls, and mailbox interrupt enables.
- GPU IOV fields include virtual reset request, VM init status, reset notification, total/consumed framebuffer accounting, idle latency, and six MMIO map ranges in both `BIF_GPUIOV_*` and non-prefixed `BIF_*` forms.
- PCI config-space and capability fields begin with `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST/BAR/ROM/capability pointer fields, subsystem IDs, and interrupt line/pin. They continue through PMI, PCIe capability, device/link control and status, MSI/MSI-X, vendor-specific extended capabilities, VC, serial number, AER, BAR resizing, power budget, DPA, secondary PCIe, lane equalization, ACS, ATS, PRI, PASID, TPH, multicast, LTR, ARI, and SR-IOV capability/control fields.
- GPU IOV vendor-specific PCIe capability fields include GPUIOV VSEC headers, SR-IOV shadow, command control/status, reset notification, VM init/busy status, context metadata, total framebuffer accounting, per-VF framebuffer offset/size for VF0-VF15, GPU idle latency, MMIO map ranges, and scheduler registers.
- Internal PCIe wrapper/control/debug fields include indirect `PCIE_INDEX/DATA`, link-count controls, eFuse straps, wrapper scratch/misc/adapt controls, hardware debug bits, NAK counters, `PCIE_CNTL`, `PCIE_CONFIG_CNTL`, debug/interrupt status, RX/TX attributes, CI control, bus control, LC state/status snapshots, WPR reset controls, last TLP capture registers, I2C register bridge, PCIe P/PHY status/control, OBFF, TX LTR, idle status, and several performance-counter selector/result groups.
- Strap and PRBS groups include `PCIE_STRAP_F0`, `PCIE_STRAP_F1`, limited F2-F6 entries, MSI-X/misc/PI/I2C strap fields, PRBS clear/status/misc/user-pattern/bitcount/error-count registers, and F0 DPA capability/control/allocation fields.
- Reset and low-level PHY/control groups include `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, command/control banks `SWRST_COMMAND_0/1`, `SWRST_CONTROL_0` through `6`, endpoint reset command/control, `CPM_CONTROL`, `GSKT_CONTROL`, `LM_CONTROL`, lane TX/RX muxes, lane enable, PRBS lane control, lane power controls, PB0 global controls/status/overrides/straps, PB0 DFT controls/status, RO PLL controls/overrides/status, and LC0/LC1 PLL controls/overrides/status.

## Control Flow

There is no runtime control flow in this chunk. The implicit flow is compile-time field extraction and composition:

1. Driver code reads a 32-bit MMIO/config register or prepares a new register value.
2. Code masks a field with `<REGISTER>__<FIELD>_MASK`.
3. Code shifts values using `<REGISTER>__<FIELD>__SHIFT`.
4. Code writes the composed register value through AMDGPU register access helpers.

Several visible register families imply hardware sequencing, but the sequencing logic is outside this header. Examples include mailbox valid/ack handshakes, ring-buffer read/write pointers, HDP/garlic flush request/done polling, SWRST command/status transitions, endpoint FLR reset behavior, PCIe retrain/equalization fields, and power-isolation/BACO/VDDGFX enable and status fields.

## State and Data Model

- The software state exposed by this chunk is purely preprocessor state. All names expand to integer constants and are globally visible after inclusion.
- The represented runtime state is hardware register state: PCI config-space bits, memory-mapped BIF/PCIe control bits, power-management controls, reset controls, mailbox/ring-buffer state, flush request/done state, error status/mask/severity state, and PHY/PLL/debug state.
- Most values are 32-bit masks. Shifts range from zero to bit 31. Some fields occupy whole 32-bit registers; others define narrow single-bit enables/status flags or multi-bit encoded selectors.
- Repeated register families encode arrays by name rather than by typed data structure: BIOS scratch 0-15, peer offsets 0-3, VDDGFX ranges, garlic flush address windows 0-7, CP0-CP9/SDMA flush bits, PCIe lane equalization 0-15, VF framebuffer entries 0-15, PRBS error counters 0-15, and lane mux/power-control groups.
- Several groups intentionally mirror PCI/PCIe specification layouts. `COMMAND`, `STATUS`, MSI/MSI-X, AER, ACS, ATS, PASID, PRI, SR-IOV, LTR, ARI, VC, and link/device capability fields are register-field declarations, not policy code.

## Dependencies

- The header depends on consumers including it alongside address-definition headers such as the matching BIF 5.0 `*_d.h`/offset files. This chunk gives masks and shifts only; it does not define the MMIO register addresses used to access those fields.
- Known include users in this tree include SMU7-era BACO and SMU manager code such as `fiji_baco.c`, `polaris_baco.c`, `tonga_baco.c`, `smu7_baco.c`, and SMU manager headers/sources that include `bif/bif_5_0_sh_mask.h`.
- Generic AMDGPU register helpers, PCI config accessors, and power-management sequences are required to interpret these constants. This header does not provide locking, ordering, polling, or read-modify-write behavior.
- Hardware meaning depends on AMD BIF 5.0 register documentation or the generator database. The comments in this chunk identify the file as register documentation, but individual macros have no explanatory comments.
- Macros overlap names with other generated ASIC register headers. Correct include selection depends on the target ASIC/IP block generation; mixing BIF versions can silently compile while producing wrong bit operations if shared macro names have different values.

## Risks and Invariants

- This is generated hardware ABI data. Manual edits are high risk because call sites depend on exact spelling and exact numeric values.
- The pair naming convention is the main invariant. A missing `_MASK` or `__SHIFT`, or a spelling drift between the pair, can break consumers only when a particular field is compiled.
- Some field names include doubled suffixes such as `*_MASK_MASK` for fields whose logical name already ends in `MASK` (`BF_ANA_ISO_CNTL__BF_ANA_ISO_DIS_MASK_MASK`, `MSIX_MSG_CNTL__MSIX_FUNC_MASK_MASK`, `PCIE_PRBS_MISC__PRBS_CHK_ERR_MASK_MASK`). Tools must not assume a single `_MASK` suffix separates register field names from generated suffixes.
- Full-register masks such as `0xffffffff` should be treated as unsigned 32-bit values by consumers. Signed integer assumptions can cause warnings or bad comparisons on some compilers or static analysis paths.
- Control and status macros sit side by side without access-mode metadata. Write-one-to-clear, read-only, sticky, shadowed, and strap-derived fields cannot be identified from this chunk alone.
- Many groups represent reset, power gating, link training, and PLL override fields. Incorrect write sequencing can hang hardware, lose PCIe link, corrupt power-state transitions, or break virtualization isolation.
- Repeated families invite ad hoc code generation by string matching, but the naming is not perfectly uniform across groups. For example, GPUIOV fields use both `BIF_GPUIOV_*` MMIO names and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` config-space names for related concepts.
- The chunk ends at line 4614 after `PB0_PLL_LC1_SCI_STAT_OVRD_REG0`; the immediately following lines continue with `PB0_PLL_LC2_SCI_STAT_OVRD_REG0`. Any analysis of PB0 LC PLL status families is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- The include guard closes after this chunk, so the complete header structure requires later lines.
- `PB0_PLL_LC2_SCI_STAT_OVRD_REG0` and subsequent PB0/PIF/LC/PLL/register families continue in following chunks.
- This chunk defines masks and shifts only. Matching register address macros, base-index constants, and any generated default values must be resolved from companion BIF headers and other AMDGPU ASIC register directories.
- Runtime semantics for BACO, VDDGFX, doorbells, HDP/garlic flushes, mailbox/ring-buffer operations, SR-IOV/GPUIOV management, PCIe link control, SWRST, lane muxing, PRBS, and PLL overrides are in driver source files outside this header.
- Access width, reset values, read/write permissions, write-one-to-clear behavior, required delays, and polling timeouts are not visible in this chunk and must be supplied by hardware documentation or consuming code.


### chunk_b04f8970c2a5_0002 lines 4615-8565

# Chunk Research: chunk_b04f8970c2a5_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`
Line range: 4615-8565

## Scope

This chunk is a generated-style AMD BIF 5.0 register bitfield header segment. It contains 3,951 `#define` entries: 1,976 `*_MASK` macros and 1,975 `*__SHIFT` macros. There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The slice starts in the PB0 PLL LC status-override area and ends in the middle of PB1 TX lane 14 override definitions. Most definitions appear as paired macros where the field name has a mask macro and a shift macro:

`<REGISTER>__<FIELD>_MASK`
`<REGISTER>__<FIELD>__SHIFT`

These macros are compile-time API constants used by other AMDGPU/BIF code to compose, extract, or update 32-bit MMIO register fields.

## API Surface

The exported API is entirely preprocessor symbols for BIF 5.0 register fields. The main register families visible in this chunk are:

- `PB0_PLL_LC2_SCI_STAT_OVRD_REG0` and `PB0_PLL_LC3_SCI_STAT_OVRD_REG0`: PLL LC power status override fields for PB0 LC2/LC3.
- `PB0_RX_GLB_CTRL_REG0` through `PB0_RX_GLB_CTRL_REG8`: global PB0 RX adaptation, CDR, DFE, LEQ, FOM, DLL, DCLK, frontend power, and L0/L0s/L1 timing controls.
- `PB0_RX_GLB_SCI_STAT_OVRD_REG0`, `PB0_RX_GLB_OVRD_REG0`, and `PB0_RX_GLB_OVRD_REG1`: PB0 RX SCI update-ignore fields and direct override value/enable pairs for RX adaptation, resets, clocks, DLL, frontend, idle-detect, auxiliary power, and FOM/tracking controls.
- `PB0_RX_LANE0` through `PB0_RX_LANE15`: per-lane RX control and SCI status override fields, including backup bits, analog debug select, BSCAN enable, power scaling override, electrical-idle detector enable, idle threshold, RX power, ELECIDLEDETEN, REQUESTTRK, ENABLEFOM, REQUESTFOM, and RESPONSEMODE.
- `PB0_TX_GLB_CTRL_REG0`, `PB0_TX_GLB_LANE_SKEW_CTRL`, `PB0_TX_GLB_SCI_STAT_OVRD_REG0`, `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG0` through `REG3`, and `PB0_TX_GLB_OVRD_REG0` through `REG4`: PB0 TX global timing, lane skew, SCI override, coefficient accept table, clock/power/data override, and training/coefficient control fields.
- `PB0_TX_LANE0` through `PB0_TX_LANE15`: per-lane TX control, override, and SCI status override fields for DISPCLK mode, data inversion, swing boost, PRBS debug, DCLK/data/driver/frontend power overrides, TX power, margin, deemphasis, coefficient ID, and coefficient value.
- `PB1_GLB_CTRL_REG0` through `PB1_GLB_CTRL_REG5`, `PB1_GLB_SCI_STAT_OVRD_REG0` through `REG4`, and `PB1_GLB_OVRD_REG0` through `REG2`: PB1 global control/status/override fields including PHY reset, lane enable, PLL routing, rate-change, PWRGOOD, RX detect, pipe reset, force-coefficient-update, and per-lane SCI status override values.
- `PB1_HW_DEBUG`: 32 debug bus field pairs named `HW_00_DEBUG` through `HW_31_DEBUG`.
- `PB1_STRAP_GLB_REG0` through `REG2`, `PB1_STRAP_TX_REG0`, `PB1_STRAP_RX_REG0` through `REG1`, `PB1_STRAP_PLL_REG0`, and `PB1_STRAP_PIN_REG0`: PB1 strap-derived reset/default configuration fields for quick simulation, DFT, PLL, lane reversal, RX/TX tuning, power-good override, spread spectrum, TX deemphasis/swing, RX adaptation, and pin-derived lane-width settings.
- `PB1_DFT_JIT_INJ_REG0` through `REG2`, `PB1_DFT_DEBUG_CTRL_REG0`, and `PB1_DFT_JIT_INJ_STAT_REG0`: PB1 design-for-test jitter injection controls, debug selector, and injection status fields.
- `PB1_PLL_RO_GLB_CTRL_REG0`, `PB1_PLL_RO0_CTRL_REG0`, `PB1_PLL_RO0_OVRD_REG0` through `REG1`, and `PB1_PLL_RO0` through `PB1_PLL_RO3_SCI_STAT_OVRD_REG0`: PB1 ring-oscillator PLL global, control, override, and power/status fields.
- `PB1_PLL_LC0_CTRL_REG0`, `PB1_PLL_LC0_OVRD_REG0` through `REG1`, and `PB1_PLL_LC0` through `PB1_PLL_LC3_SCI_STAT_OVRD_REG0`: PB1 LC PLL control, override, and power/status fields.
- `PB1_RX_GLB_*`, `PB1_RX_LANE0` through `PB1_RX_LANE15`, `PB1_TX_GLB_*`, and `PB1_TX_LANE0` through partial `PB1_TX_LANE14_OVRD_REG0`: PB1 mirrors the PB0 RX/TX global and lane-level macro structure for the second PHY block.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is in downstream users that include this header and use these constants with register access helpers, usually following patterns such as:

- mask and shift a value before writing a field;
- mask and shift a register read to extract a field;
- combine multiple field values into a single 32-bit register write;
- set an `*_OVRD_EN` bit with the matching `*_OVRD_VAL` field to force hardware behavior.

Within this chunk, the ordering is significant as register-documentation structure rather than C execution order. It follows hardware block order: remaining PB0 PLL status, PB0 RX global/lane, PB0 TX global/lane, PB1 global/strap/DFT/PLL, PB1 RX global/lane, then PB1 TX global/lane.

## State Model

The macros describe hardware state fields, not software-owned state. The important state domains visible here are:

- RX adaptation state: GEN1/GEN2/GEN3 adaptation modes, reset modes, CDR gains/timing, LEQ/DFE/FOM timing and bypass controls, DLL lock timing, DCLK gating, auxiliary/frontend/idle-detect power behavior.
- RX per-lane status/override state: lane-specific power states and SCI-facing signals for tracking, FOM, electrical idle, and response mode.
- TX global training state: TX driver assertion/deassertion delays, repeater reset settings by generation, lane skew control, coefficient rounding, coefficient accept tables, and coefficient update/training handshake fields.
- TX per-lane state: per-lane power, data enable, frontend/driver power, margin, deemphasis, and coefficient state.
- PB1 global PHY state: reset, lane enable, PLL selection/routing, power-good, RX detect, pipe reset, rate change, and SCI status override values.
- Strap/default state: PB1 reset-time configuration fields that may seed runtime register defaults or hardware behavior before driver programming.
- PLL state: RO and LC PLL configuration, power, VCO tuning, reference clock, and SCI status override fields.
- DFT/debug state: PB1 hardware debug outputs and jitter-injection controls/status.

The repeated lane macros encode one lane index into both the register name and field suffix. Consumers that generate register names or build tables must keep the lane suffix aligned with the selected register address.

## Dependencies

This chunk depends on the containing header guard and license prologue outside the requested range. It also depends on companion BIF 5.0 register address headers that define the corresponding register offsets; this file only gives masks and shifts.

Downstream users are expected to supply:

- MMIO/register read-modify-write helpers;
- field composition/extraction helpers or local bit operations;
- the matching `bif_5_0` register offset definitions;
- ASIC-specific knowledge about valid field values, sequencing, and which PB0/PB1 lanes physically exist on a given device.

The PB0/PB1 RX and TX definitions are structurally mirrored. That symmetry is a dependency for any table-driven code that tries to share logic between PHY blocks, but it is not enforced by C types.

## Risks

- Off-by-one chunk boundaries: line 4615 starts at `PB0_PLL_LC2_SCI_STAT_OVRD_REG0`; earlier LC0/LC1 and PB0 LC0 override definitions are outside this chunk. Line 8565 ends before the complete PB1 TX lane 14 override/status block and before lane 15 definitions.
- Macro naming is the ABI. Typos or generator quirks cannot be caught by the compiler unless a consumer references the missing exact symbol. Notably, `PB1_STRAP_GLB_REG0__STRAP_RX_TRK_MODE_0__MASK` and `PB1_STRAP_GLB_REG0__STRAP_RX_TRK_MODE_0___SHIFT` use an unusual underscore pattern compared with most `*_MASK`/`*__SHIFT` pairs.
- The macros carry raw masks only; they do not validate that a shifted value fits in the field. Callers must mask or range-check values before composing writes.
- Many fields are hardware override enables paired with override values. Setting an enable bit without the intended value, or writing stale values while enabling overrides, can force PHY power, reset, clock, training, or status behavior.
- Per-generation RX fields use compact adjacent bit ranges for GEN1/GEN2/GEN3. Mixing generation-specific masks or shifts can silently program the wrong speed profile.
- Per-lane definitions are repetitive and easy to index incorrectly. A lane-number mismatch between address selection and macro suffix would compile but target the wrong field semantics.
- Strap, DFT, PLL, and debug fields may be unsafe to alter after initialization unless the hardware programming sequence allows it. This header provides no sequencing rules.

## Unresolved Cross-Chunk References

- The containing header guard and the beginning of `bif_5_0_sh_mask.h` are outside this chunk.
- Earlier PB0 definitions before line 4615 include the start of the PB0 PLL LC section, including LC0/LC1 SCI status override fields and LC0 control/override fields.
- Later lines after 8565 complete `PB1_TX_LANE14_OVRD_REG0`, add `PB1_TX_LANE14_SCI_STAT_OVRD_REG0`, and continue with `PB1_TX_LANE15` and any remaining BIF mask definitions.
- Register offset definitions are not present in this file slice and must be correlated with the companion BIF 5.0 offset header.
- Field value enumerations, legal programming sequences, and hardware-generation constraints are not encoded here; they must be recovered from downstream driver usage or hardware documentation.


### chunk_664efdbc59d1_0003 lines 8566-11496

# Chunk Research: chunk_664efdbc59d1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`
Line range: 8566-11496

## Scope

This chunk is the final 2,931-line slice of the AMD GPU BIF 5.0 register bitfield mask header. It contains preprocessor `#define` constants only, followed by the file's closing include guard line. There are no C functions, structs, enums, storage objects, inline helpers, or executable statements in this range.

The visible content is 2,929 macro definitions: 1,464 names ending in `_MASK` and 1,465 names ending in `__SHIFT`. The one extra shift macro is caused by the chunk beginning inside the `PB1_TX_LANE14_OVRD_REG0` definition group; its matching earlier mask macros are in the previous chunk.

The chunk covers the tail of the per-lane `PB1_TX_LANE14`/`PB1_TX_LANE15` transmit field macros, then broad `PB0_PIF_*` and `PB1_PIF_*` PHY Interface definitions, PCIe core/link-control definitions, MSI-X vector fields, RFE reset/powerdown fields, and BIF impedance-calibration fields.

## APIs And Interfaces

The "API" is a generated-style macro namespace consumed by AMDGPU low-level register access code. Each register field exposes constants in the conventional AMD header shape:

```c
#define REGISTER__FIELD_MASK  0x...
#define REGISTER__FIELD__SHIFT 0x...
```

Callers combine these macros with register offsets from the companion `bif_5_0_d.h` header and with DRM/AMDGPU register helpers that perform masked reads, writes, or field packing. The macros do not evaluate hardware directly; they document bit placement and provide constants for manipulating memory-mapped BIF registers.

Major visible register-family interfaces include:

- `PB0_PIF_*` and `PB1_PIF_*`: duplicated PHY Interface control/status, strap, lane override, command bus, global override, TX/RX power, and lane mapping fields for two PCIe/BIF PHY blocks.
- `PCIE_TX_*`, `PCIE_RX_*`, and `PCIE_FC_*`: transaction/link packet control, sequence/replay, credit advertisement/allocation/status, and error control fields.
- `PCIE_LC_*`: link controller state, link width, speed, equalization, FTS, CDR, lane control, coefficient override, and bandwidth-change fields.
- `PCIEP_*`: PCIe port strap, scratch/debug, port control, error injection, SR-IOV private control, BCH ECC, and hot-plug interrupt fields.
- `PCIEMSIX_*`: MSI-X table vector address/data/control and pending-bit-array fields for vectors 0-3.
- `BIF_RFE_*`, `BIF_PWDN_*`, and `BIF_IMPCTL_*`: reset front-end snoop/reset/powerdown/timeout/MMCFG and impedance-control calibration fields.

## Control Flow

There is no local control flow. At compile time, the preprocessor substitutes these constants wherever included source uses them. Runtime behavior emerges only in external code that selects a register, reads or writes a 32-bit register value, applies a `_MASK`, and shifts by the paired `__SHIFT`.

The implicit control patterns represented by the fields are hardware state machines rather than C branches:

1. PIF TX/RX power management fields select or report lane power behavior in S2, speed-change, off, degraded, unused, init, PLL-off, L1, and similar states.
2. PIF command/status fields expose per-lane `TXPHYSTATUS`, `RXPHYSTATUS`, core ready bits, electrical idle state, reset signals, link speed, powerdown, and PLL power state.
3. Per-lane `PB0_PIF_LANE[0-7]_OVRD` and `PB1_PIF_LANE[0-7]_OVRD` groups expose override values/enables for receiver detection, electrical-idle detection, polarity inversion, link speed, power state, PLL powerdown, reset, data enable, EIE handling, beacon, and CDR-related behavior.
4. `PCIE_LC_*` fields configure link training/retraining, width negotiation, speed negotiation, equalization, CDR, lane reversal/disabling, FTS counts, and link-state history capture.
5. RFE reset/powerdown and impedance fields expose control knobs and status bits for reset propagation, master timeouts, client soft resets, powerdown handshakes, and impedance calibration.

## State And Data

All state in this chunk is declarative bit layout. It does not allocate storage. The mutable state these macros target resides in BIF/PCIe hardware registers outside this header.

The definitions are organized into repeated, symmetry-sensitive groups:

- The first lines continue `PB1_TX_LANE14_OVRD_REG0` and then finish lane 14/15 TX override/status fields. Lane 14 is only partial in this chunk; lane 15 is complete.
- `PB0_PIF_*` defines scratch/debug/strap/control, TX/RX control, global override, command bus, and lane override fields for lanes 0-7.
- `PB1_PIF_*` repeats the same PIF macro pattern for the second PHY block, also lanes 0-7.
- `PCIE*` and `PCIEP*` groups describe PCIe packet, credit, error, link controller, strap, hot-plug, and MSI-X fields.
- The final `BIF_*` groups describe RFE reset/powerdown, master command status, MMCFG routing, impedance override, sampling, RX calibration, TX pulldown calibration, TX pullup calibration, and continuous calibration period.

Field widths range from single-bit flags to full 32-bit values. Common masks include lane bitmaps, small enumerated fields, timer/counter fields, and full-register payloads such as scratch, MSI-X message data, MSI-X high address, and continuous calibration period.

## Dependencies

This header depends on the matching register-address header for complete use. The mask/shift macros name register fields but do not define register offsets. In this ASIC register layout, the companion is expected to be the same-generation BIF address header under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/`.

External dependencies are compile-time consumers in AMDGPU/DRM code that include the header and use kernel register access helpers. Typical dependency direction is from implementation files to this header, not from this header to other code. This chunk itself has no `#include` directives and uses only integer literal macro replacement.

The final line closes the `BIF_5_0_SH_MASK_H` include guard. The opening guard and all preceding macro definitions are outside this chunk, so the chunk is not independently includable as a complete header.

## Risks

The main risk is silent hardware misprogramming from any incorrect constant. A wrong `_MASK` can clear or set unrelated bits in a hardware register; a wrong `__SHIFT` can pack values into the wrong field while still compiling cleanly.

The repeated `PB0`/`PB1` and lane-numbered patterns are vulnerable to copy/paste drift. A single lane suffix, mask bit, or shift value can be inconsistent with neighboring lanes and not be caught by C type checking. The chunk also starts mid-register at `PB1_TX_LANE14_OVRD_REG0`, so audits that assume every register group begins with its first field in this chunk will miss cross-boundary fields.

Several fields affect link training, equalization, CDR, reset, powerdown, MSI-X delivery, hot-plug interrupts, and impedance calibration. Incorrect use by consumers can create device enumeration failures, link instability, lost interrupts, warm/soft reset failures, or platform-specific PCIe compatibility issues.

Because this is a generated-style hardware header, manual edits are high risk unless compared against authoritative AMD register specifications or regenerated data. Formatting changes are low runtime risk but can complicate generated-header diff review.

## Unresolved Cross-Chunk References

The start of `PB1_TX_LANE14_OVRD_REG0` is in the previous chunk. This chunk begins with `TX_DRV_DATA_EN_OVRD_EN_14__SHIFT` and lacks earlier `PB1_TX_LANE14_OVRD_REG0` mask/shift pairs for DCLK and data-enable fields that are needed to understand the complete register.

The include guard opening, file-level generation context, and earlier BIF 5.0 register fields are outside this line range. Consumers need the whole header for complete macro coverage.

The companion register-address definitions are not visible here. Mapping these field masks to actual MMIO offsets requires the matching `bif_5_0_d.h` or equivalent address header and the AMDGPU call sites that use these macros.

The chunk ends at the file footer, so there is no later source chunk for this file. Any file-level merged report should reconcile this chunk with earlier chunks for complete PB/PIF lane coverage and for the header's opening guard/license/generation metadata.

