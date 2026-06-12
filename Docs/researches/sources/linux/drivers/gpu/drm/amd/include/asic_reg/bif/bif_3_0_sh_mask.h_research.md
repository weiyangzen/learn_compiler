# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_dd55fc0b0420_0001: lines 1-3813
- chunk_307b04144181_0002: lines 3814-7582
- chunk_45d0358ac94b_0003: lines 7583-8127

## Synthesized Findings

### chunk_dd55fc0b0420_0001 lines 1-3813

# Chunk Research: chunk_dd55fc0b0420_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`  
Line range: 1-3813

## Scope

This chunk is the opening portion of an AMD GPU BIF 3.0 register bitfield mask header. It contains the license block, include guard `BIF_3_0_SH_MASK_H`, and a large set of preprocessor constants that describe register field masks and bit shifts. The chunk covers top-level BIF/BACO/BIOS/BUS/MM/HDP registers, the full PB0 physical block mask set, and the beginning of the PB1 physical block mask set through `PB1_GLB_SCI_STAT_OVRD_REG4__FREQDIV_14__SHIFT`.

The file is data-only: no functions, structs, enums, executable statements, or inline helpers are defined in this range.

## APIs And Entry Points

- Public C preprocessor API: each field is exposed as paired macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Include contract: consumers include this header to construct, extract, or update bitfields in 32-bit AMD BIF 3.0 hardware registers. Register addresses are expected to come from sibling BIF register offset headers, while this file supplies only field masks and shifts.
- Top-level non-PB register families in this chunk include:
  - `BACO_CNTL`, `BF_ANA_ISO_CNTL`, `BIF_BACO_*`, `BIF_BUSNUM_*`, `BIF_DEVFUNCNUM_*`, `BIF_FB_EN`, `BIF_FEATURES_CONTROL_MISC`, `BIF_PERF*`, `BIF_RESET_EN`, `BIF_SSA_*`, and `BIF_XDMA_*`.
  - `BIOS_SCRATCH_0` through `BIOS_SCRATCH_15`.
  - `BUS_CNTL`, `CAPTURE_HOST_BUSNUM`, `CLKREQB_PAD_CNTL`, `CONFIG_*`, `HDP_*_COHERENCY_FLUSH_CNTL`, `HOST_BUSNUM`, `HW_DEBUG`, `IMPCTL_RESET`, `INTERRUPT_CNTL*`, `MASTER_CREDIT_CNTL`, `MM_*`, and `NEW_REFCLKB_TIMER*`.
- PB0 register families are substantially represented:
  - DFT/debug and jitter injection: `PB0_DFT_DEBUG_CTRL_REG0`, `PB0_DFT_JIT_INJ_REG0..2`.
  - Global control/override/status: `PB0_GLB_CTRL_REG0..5`, `PB0_GLB_OVRD_REG0..2`, `PB0_GLB_SCI_STAT_OVRD_REG0..4`, `PB0_HW_DEBUG`.
  - PIF lane/link control: `PB0_PIF_CNTL*`, `PB0_PIF_PAIRING`, `PB0_PIF_PDNB_OVERRIDE_0..15`, `PB0_PIF_PWRDOWN_0..3`, `PB0_PIF_SC_CTL`, `PB0_PIF_SEQ_STATUS_0..15`, and `PB0_PIF_TXPHYSTATUS`.
  - PLL control/status: `PB0_PLL_LC0_*`, `PB0_PLL_LC0..3_SCI_STAT_OVRD_REG0`, `PB0_PLL_RO0_*`, `PB0_PLL_RO0..3_SCI_STAT_OVRD_REG0`, and `PB0_PLL_RO_GLB_CTRL_REG0`.
  - RX control/status: `PB0_RX_GLB_CTRL_REG0..7`, `PB0_RX_GLB_OVRD_REG0..1`, `PB0_RX_GLB_SCI_STAT_OVRD_REG0`, and `PB0_RX_LANE0..15_*`.
  - TX control/status: `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG0..3`, `PB0_TX_GLB_CTRL_REG0`, `PB0_TX_GLB_LANE_SKEW_CTRL`, `PB0_TX_GLB_OVRD_REG0..4`, `PB0_TX_GLB_SCI_STAT_OVRD_REG0`, and `PB0_TX_LANE0..15_*`.
- PB1 begins near the end of this chunk with PB1 analogs of PB0 DFT, global control, global overrides, SCI status overrides, and part of hardware debug coverage.

## Control Flow

There is no runtime control flow. The only compile-time structure is:

1. License comment and include guard open the header.
2. A flat sequence of `#define` directives publishes mask/shift constants.
3. Repeated register families are laid out as generated text, often grouping lane-indexed or table-entry-indexed definitions together.

Consumers provide the actual control flow in driver code by combining these constants with register reads/writes, typically by masking existing register values and shifting field values into position.

## State And Data Flow

- The chunk defines no mutable C state. All values are compile-time integer constants.
- Each field pair encodes data-flow rules for a hardware bitfield:
  - `*_MASK` identifies the register bits occupied by the field.
  - `*__SHIFT` identifies the low-bit position used to align an unshifted logical value with that field.
- Full-width fields use `0xffffffffL` with shift `0`, such as scratch, MM data/index high, config base/memsize, and performance counter result fields.
- Lane-indexed PB0 fields repeat common layouts across lanes 0-15. Examples include RX lane SCI status fields (`RXPWR`, `RXPRESETHINT`, `ELECIDLEDETEN`, `ENABLEFOM`, `REQUESTFOM`, `RESPONSEMODE`) and TX lane SCI status fields (`TXPWR`, `TXMARG`, `INCOHERENTCK`, `DEEMPH`, `COEFFICIENTID`, `COEFFICIENT`).
- Global SCI override registers encode grouped lane ranges such as `L0T3`, `L4T7`, `L8T11`, and `L12T15`, while per-lane registers encode individual lane state.
- Several fields represent control over hardware state machines and low-level PHY behavior: BACO power/isolation/reset controls, BIF reset enables, PIF power-down/sequence status, PLL power/frequency modes, RX adaptation/CDR/DFE/FOM configuration, and TX coefficient/drive/power controls.

## Dependencies

- Depends on the C preprocessor and normal Linux kernel integer constant handling. The constants use an `L` suffix, so call sites generally rely on standard integer promotion for register-width arithmetic.
- Semantically depends on BIF 3.0 hardware register definitions elsewhere in the AMDGPU tree. This header supplies masks/shifts, not register addresses or read/write helpers.
- Expected consumers are AMD DRM driver source files and sibling generated headers under `drivers/gpu/drm/amd/include/asic_reg/bif/`.
- The macro naming convention is generated and must remain synchronized with other ASIC register headers and any code-generation source used by AMD.

## Risks And Edge Cases

- This appears generated; manual edits are high risk because regeneration can overwrite changes and because call sites depend on exact names.
- Field names are the ABI between generated headers and driver code. Renaming a macro breaks builds even if the numeric value is unchanged.
- Numeric correctness is critical. A wrong mask or shift can cause driver code to program unrelated hardware bits, affecting PCIe link state, reset behavior, power gating, interrupt delivery, or PHY tuning.
- Repeated indexed definitions are easy to misread lexicographically: entries such as lane `10` can appear before lane `1` in generated ordering, and table entries `100..109` appear before `96..99` within `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG3`.
- Some masks occupy high bits, including `0x80000000L` and `0xc0000000L`. Consumers should use unsigned/register-width types when combining or comparing values to avoid signedness surprises on platforms where `long` width differs.
- Full-register masks (`0xffffffffL`) should be treated as 32-bit register fields, not host-width all-ones values.
- Several fields are hardware override or debug controls (`*_OVRD_*`, `DBG_*`, `DFT_*`, PRBS, loopback, jitter injection). Accidental use outside intended bring-up/debug paths can destabilize hardware operation.
- The chunk starts PB1 but does not finish it, so any analysis of PB1 field coverage is incomplete without later chunks.

## Unresolved Cross-Chunk References

- The include guard opened here is closed after this chunk; later chunks must contain the trailing `#endif`.
- PB1 definitions continue after line 3813. The next line starts `PB1_GLB_SCI_STAT_OVRD_REG4__FREQDIV_15_MASK`, followed by the rest of PB1 global status, PIF, PLL, RX, TX, and likely additional BIF mask families.
- Register address definitions, if any, are outside this `*_sh_mask.h` file or in other chunks/files. Mapping these masks to MMIO offsets requires sibling register headers.
- Runtime usage sites are not visible in this chunk. Actual sequencing requirements for BACO, reset, PIF, PLL, RX, and TX fields must be resolved from AMDGPU driver code and hardware programming guides.


### chunk_307b04144181_0002 lines 3814-7582

# Chunk Research: chunk_307b04144181_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`
Line range: 3814-7582

## Scope

This chunk is a middle slice of the generated AMD BIF 3.0 shift/mask header. It contains C preprocessor `#define` constants for register field masks and bit shifts, not executable code.

The requested range starts inside the `PB1_GLB_SCI_STAT_OVRD_REG4` register-field family and ends inside the `PCIE_PRBS_ERRCNT_4` family. It is therefore not a syntactically or semantically complete register header section by itself: the include guard and earlier BIF/PB0/PB1 definitions are before the chunk, and the remaining PRBS, pads, SMBus, and file footer are after it.

## APIs And Data Defined

The public surface of this chunk is a large set of macros named in the form:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

These macros encode 32-bit hardware register fields for AMD Southern Islands BIF/PCIe programming. They are meant to be paired with register address macros from neighboring generated headers, such as `ixPCIE_LC_SPEED_CNTL` or `ixPB1_PIF_CNTL`, and then used in `RREG32_*`/`WREG32_*` read-modify-write sequences.

Major visible register families:

- `PB1_GLB_SCI_STAT_OVRD_REG4`, `PB1_HW_DEBUG`, `PB1_PIF_HW_DEBUG`: PB1 global SCI status overrides and raw debug bit fields.
- `PB1_PIF_CNTL`, `PB1_PIF_CNTL2`, `PB1_PIF_PAIRING`, `PB1_PIF_PDNB_OVERRIDE_0..15`, `PB1_PIF_PWRDOWN_0..3`, `PB1_PIF_SC_CTL`, `PB1_PIF_SEQ_STATUS_0..15`, `PB1_PIF_TXPHYSTATUS`: PB1 PHY interface controls for lane pairing, RX detect, lane power/down overrides, sideband state-control phases, per-lane sequencer status, and TX PHY status.
- `PB1_PLL_LC*`, `PB1_PLL_RO*`, `PB1_PLL_RO_GLB_CTRL_REG0`: LC/RO PLL debug, override, SCI status, clock, power, divider, feedback, reference, and gating fields.
- `PB1_RX_GLB_*`, `PB1_RX_LANE0..15_*`: RX global and per-lane adaptation, CDR, LEQ, DLL, FOM, power, electric-idle, preset-hint, and SCI status override fields.
- `PB1_TX_GLB_*`, `PB1_TX_LANE0..15_*`: TX global coefficient accept tables, skew controls, power/clock/data overrides, and per-lane TX coefficient, margin, deemphasis, PRBS, and power fields.
- `PCIE_BUS_CNTL`, `PCIE_CFG_CNTL`, `PCIE_CI_CNTL`, `PCIE_CNTL`, `PCIE_CNTL2`, `PCIE_CONFIG_CNTL`, `PCIE_ERR_CNTL`, `PCIE_INT_CNTL`, `PCIE_INT_STATUS`: PCIe bus, configuration, client-interface, error, and interrupt field definitions.
- `PCIE_F0_DPA_*`, `PCIE_FC_*`: function 0 dynamic power allocation and flow-control credit fields.
- `PCIE_LC_*`: link-control fields for CDR, ASPM/L0s/L1 behavior, link width, speed changes, training, equalization coefficients, N_FTS, status, and a history of previous link states.
- `PCIE_P_*`: physical layer control, decoder status, buffer status, lane status, and miscellaneous error indicators.
- `PCIE_PERF_*`: PCIe performance counter event selection, port-clock selection, counter values, and global counter control.
- `PCIEP_*`, `PCIE_PORT_INDEX`, `PCIE_PORT_DATA`: PCIe port endpoint/control/debug and indexed port access fields.
- `PCIE_PRBS_CLR` and the beginning of `PCIE_PRBS_ERRCNT_0..4`: PRBS checker clear and per-lane error counter masks. The `PCIE_PRBS_ERRCNT_4` shift macro is just outside this chunk.

## Control Flow

There is no direct runtime control flow in this range. The chunk affects control flow only after inclusion in C files that use the masks and shifts to interpret or modify hardware register values.

Visible downstream patterns in the tree include:

- Reading `PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_*` to report current PCIe generation in `si_get_current_pcie_speed`.
- Setting `PCIE_LC_SPEED_CNTL__LC_FORCE_EN_SW_SPEED_CHANGE_MASK`, `PCIE_LC_SPEED_CNTL__LC_FORCE_DIS_HW_SPEED_CHANGE_MASK`, and `PCIE_LC_SPEED_CNTL__LC_INITIATE_LINK_SPEED_CHANGE_MASK` during Southern Islands PCIe speed changes.
- Reading and writing `PCIE_LC_LINK_WIDTH_CNTL` fields to renegotiate or reconfigure lane width.
- Programming ASPM and power behavior with `PCIE_LC_CNTL`, `PCIE_LC_CNTL3`, `PCIE_P_CNTL`, `PB1_PIF_PWRDOWN_*`, and `PB1_PIF_CNTL` fields.

Those read-modify-write sequences live outside this chunk; the chunk only supplies the numeric bit positions.

## State And Data Effects

The macros themselves have no storage, side effects, or initialization. When used by driver code, they directly shape hardware state in the BIF/PCIe/PIF block:

- Link state: current/target PCIe speed, link-width negotiation, recovery/reconfiguration triggers, state history, and training policy.
- Power state: L0s/L1/L2/L3 behavior, lane power-down, PLL power/ramp timing, clock gating, TX/RX power overrides, and dynamic lane power state.
- Signal integrity and PHY tuning: RX adaptation/CDR/LEQ/FOM controls, TX coefficients, TX margin/deemphasis, lane skew, PLL divider/reference/feedback overrides, and PRBS diagnostics.
- Error and interrupt state: AER/error reporting controls, generated CRC error injection bits, interrupt enables/status bits, decoder/buffer/misc physical-layer error indicators.
- Performance/debug state: debug buses, hardware debug bit arrays, performance counter event selection, counter reset/enable/shadow write, and PRBS error counters.

## Dependencies

- The file is protected by `BIF_3_0_SH_MASK_H`, defined before this chunk and closed after it.
- Register address/index macros are not defined here; consumers need companion BIF 3.0 register definition headers such as the generated `*_d.h` files that provide `ix...` names.
- Consumers include this header from Southern Islands paths such as `amdgpu/si.c`, `gmc_v6_0.c`, `gfx_v6_0.c`, `dce_v6_0.c`, and `legacy-dpm/si_dpm.c`.
- Practical use depends on AMDGPU register access helpers such as `RREG32_PCIE`, `WREG32_PCIE`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and PB/PIF indexed access helpers. These are outside this chunk.
- Many field names are mirrored across related ASIC generations and blocks. Correct inclusion ordering matters because generic names such as `PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_MASK` also appear in other generated mask headers for other ASICs.

## Risks And Invariants

- Mask/shift pairs must remain consistent. A wrong shift with the right mask, or the inverse, can silently program the wrong hardware bits.
- Some register families are lane-indexed and repeated for lanes 0..15. Missing or reordering one lane macro can break generated-code assumptions and make copy/paste comparisons misleading.
- The chunk boundary splits complete logical families: the beginning omits earlier `PB1_GLB_SCI_STAT_OVRD_REG4` fields, and the ending includes only `PCIE_PRBS_ERRCNT_4__PRBS_ERRCNT_4_MASK` without its shift definition.
- Several masks affect link training, ASPM, PLL power, lane power, and speed changes. Incorrect use can cause link instability, failed retraining, hangs during suspend/resume, bad power management, or misleading PCIe generation/width reporting.
- Debug and error-injection fields such as PRBS controls and generated CRC error bits should not be treated as harmless diagnostics when exposed through production paths.
- Since this is generated hardware-description data, manual edits are high risk unless checked against AMD register specifications and companion address headers.

## Unresolved Cross-Chunk References

- Earlier chunks define the include guard, BACO/BIF/PB0 fields, and the first part of PB1 SCI override state.
- Later chunks finish the PRBS counter fields and define additional PRBS misc/status/user-pattern/bit-count fields plus pad and SMBus fields.
- Register address definitions for these masks are outside this file.
- The hardware meanings and legal values for enumerated fields such as link speed, link width, PLL power state, RX/TX power state, equalization coefficients, and CDR/LEQ tuning are not fully specified by this mask header.
- Full behavior depends on consumers in `si.c`, `si_dpm.c`, and related AMDGPU files that decide when to read, set, clear, or poll these fields.


### chunk_45d0358ac94b_0003 lines 7583-8127

# Chunk Research: chunk_45d0358ac94b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`  
Line range: 7583-8127

## Scope

This chunk is the final slice of `bif_3_0_sh_mask.h`. It contains generated preprocessor constants for AMD BIF 3.0 register field masks and bit shifts, then closes the header guard with `#endif` at line 8127. There are no C functions, structs, runtime branches, or direct MMIO accesses in this chunk; its public surface is the set of `#define` names consumed by AMDGPU register programming code together with matching register address definitions from companion headers such as `bif_3_0_d.h`.

## APIs and Exports

The exported API is macro-only. Each register field normally has two constants:

- `<REGISTER>__<FIELD>_MASK`, a literal bit mask, usually suffixed with `L`.
- `<REGISTER>__<FIELD>__SHIFT`, the least-significant bit position used to pack or unpack that field.

Major register groups visible in this chunk:

- `PCIE_PRBS_*` at lines 7583-7623: PRBS error counters 4-9, freerun, high/low bit count, PRBS misc control, PRBS status, and user pattern fields.
- `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, and related reserved/scratch definitions at lines 7624-7661: link-control and miscellaneous strap fields for lane reversal, lane negotiation, compliance, skip/FTS counts, OBFF, extended format, and E2E prefix support.
- `PCIE_RX_CNTL2`, `PCIE_RX_CNTL3`, and `PCIE_RX_CNTL` at lines 7664-7733: receive-side ignore/error-policy fields, NAK generation controls, completion timeout fields, and PASID/ATS/Page Request-related unsupported-request controls.
- `PCIE_RX_CREDITS_*`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_LAST_TLP*`, `PCIE_RX_NUM_NAK*`, and `PCIE_RX_VENDOR_SPECIFIC` at lines 7734-7763: RX credit allocations, sequence tracking, last received TLP capture, NAK counters, and vendor-specific status/data fields.
- `PCIE_STRAP_F0`, `PCIE_STRAP_F1`, `PCIE_STRAP_F2`, and reserved `PCIE_STRAP_F3` through `PCIE_STRAP_F7` at lines 7766-7853: per-function strap capability bits for enable, legacy device type, MSI, VC, DSN, AER, ACS, BAR, power, DPA, ATS, page request, and PASID on functions 0-2; functions 3-7 are represented as full-width reserved fields.
- `PCIE_STRAP_I2C_BD`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_MISC`, and `PCIE_STRAP_PI` at lines 7854-7891: I2C debug strap fields, compliance and master completion timeout fields, link/PASID/FLR/64-bit addressing/reversal straps, and simulation/test toggle fields.
- `PCIE_TX_*` at lines 7892-8003: TX ACK latency, TX control behavior, credit advertised/init/status registers, replay timer/count, requester ID, outstanding non-posted request control, TX sequence numbers, last TLP capture, and vendor-specific TX data.
- `PCIE_WPR_CNTL` at lines 8004-8017: warm/power reset enable fields for hot reset, link down/disable, correctable reset, register reset, sticky reset, and PHY reset.
- `PEER[0-3]_FB_OFFSET_*` and `PEER_REG_RANGE[0-1]` at lines 8018-8049: peer framebuffer offset high/low fields, peer enable bits, and peer register aperture start/end fields.
- `SLAVE_HANG_ERROR`, `SLAVE_HANG_PROTECTION_CNTL`, and `SLAVE_REQ_CREDIT_CNTL` at lines 8050-8075: hang-source status bits, hang-protection timer selection, and request-credit allocations for SRBM, VGA, HDP, ROM, AZ, and XDMA.
- `SMBCLK_PAD_CNTL`, `SMBDAT_PAD_CNTL`, and `SMBUS_BACO_DUMMY` at lines 8076-8125: SMBus clock/data pad configuration fields and a full-width BACO dummy data register.

## Control Flow

There is no executable control flow in this chunk. All behavior is deferred to downstream code that includes this header and combines these masks/shifts with register read-modify-write helpers. The only preprocessor control-flow element visible in the range is the terminating `#endif`, which closes the `BIF_3_0_SH_MASK_H` include guard opened earlier in the file.

At compile time, these macros provide constants. At runtime, any effective behavior depends on consumers choosing a matching register address, reading or constructing a 32-bit register value, applying the mask and shift, and writing the result through AMDGPU MMIO/indexed-register helpers.

## State Model

The chunk describes hardware state layouts rather than storing software state.

- PRBS state includes per-lane or per-counter error counts, lock/status bits, bit counters, data-rate selection, checker error masks, and user pattern control.
- PCIe RX state covers error-ignore policy, unsupported-request treatment for PASID/ATS/page-request message cases, completion timeout policy, sequence numbers, NAK counts, last TLP snapshots, and credit allocation.
- PCIe TX state covers ordering/snoop override controls, FC update timeout behavior, advertised and initialized credits for posted/non-posted/completion traffic, current credit status, credit error bits, replay counters/timers, requester ID, and outstanding NP request limits.
- Strap state describes capability/configuration bits sampled or exposed through strap registers, including function enables and capabilities such as MSI, AER, ACS, ATS, PASID, page request, DPA, BAR, VC, FLR, 64-bit master addressing, and lane reversal.
- Peer and slave-side state describes peer framebuffer apertures, peer register ranges, hang-source status, hang protection timing, and request-credit allocation across BIF clients.
- SMBus/BACO state describes pad electrical/configuration fields and a dummy BACO data register.

All masks in this chunk are 32-bit field masks. Several registers are full-width (`0xffffffffL`) or near-full-width fields, so callers must preserve unrelated bits explicitly when programming only one field.

## Dependencies

Visible local dependencies:

- The macros depend on the header guard and license/header context from earlier lines in the same file.
- Register address macros are not in this chunk. For BIF 3.0, matching names are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_d.h`, for example `ixPCIE_PRBS_MISC`, `ixPCIE_RX_CNTL`, `ixPCIE_STRAP_F0`, `ixPCIE_TX_CNTL`, `ixPCIE_TX_CREDITS_*`, `mmPEER0_FB_OFFSET_LO`, `mmSLAVE_REQ_CREDIT_CNTL`, `mmSMBCLK_PAD_CNTL`, `mmSMBDAT_PAD_CNTL`, and `mmSMBUS_BACO_DUMMY`.
- The naming convention matches other generated ASIC register headers in the same directory, including later BIF generations. Consumers must use the mask header that corresponds to the ASIC address header and hardware generation.

External dependencies are implicit: these constants are meaningful only with the AMDGPU register access layer and the BIF 3.0 hardware register specification. This file itself does not include helper macros, type declarations, or register access functions.

## Risks

- Address/mask generation mismatch: using these BIF 3.0 masks with a different generation's address header can silently program the wrong bits, especially where later generations add fields or shift PRBS bits differently.
- Read-modify-write hazards: many registers contain multiple independent fields. A consumer that writes a raw shifted field without preserving masked-off bits can alter unrelated hardware policy.
- Error masking risk: RX control fields with names like `RX_IGNORE_*` and `RX_PCIE_CPL_TIMEOUT_DIS` can suppress or disable detection/reporting of PCIe errors if set incorrectly.
- Strap/capability risk: `PCIE_STRAP_F*` and `PCIE_STRAP_MISC*` fields represent advertised or latched capabilities. Incorrect programming or interpretation can affect PCIe feature exposure such as PASID, ATS, AER, ACS, page request, FLR, and link configuration.
- Credit/deadlock risk: RX/TX credit fields and slave request-credit fields directly influence flow control. Incorrect values can cause underutilization, stalls, timeout behavior, or difficult-to-debug bus hangs.
- Full-width reserved fields: reserved registers and fields such as `PCIE_STRAP_F3__RESERVED_MASK` through `PCIE_STRAP_F7__RESERVED_MASK` expose masks but not semantics; software should avoid treating them as safe programmable state without specification support.
- Literal type variation: this chunk uses `L` suffixes on many masks. Consumers that mix signed arithmetic, non-32-bit assumptions, or narrow types may mishandle high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- The chunk begins with `PCIE_PRBS_ERRCNT_4__PRBS_ERRCNT_4__SHIFT`; the matching `PCIE_PRBS_ERRCNT_4__PRBS_ERRCNT_4_MASK` appears immediately before this line range and must be covered by the previous chunk.
- Earlier chunks define the file-level include guard opening, preceding BIF 3.0 mask groups, and the first PRBS counter fields (`PCIE_PRBS_ERRCNT_0` through part of `PCIE_PRBS_ERRCNT_4`). They are needed for a complete whole-file macro inventory.
- This final chunk closes the header guard with `#endif`; merged research should note that the file is a generated constant header whose structure spans all chunks.
- Address definitions for registers in this chunk are outside this file, primarily in `bif_3_0_d.h`; merged research should connect these mask/shift definitions to their address counterparts rather than treating them as standalone MMIO locations.

