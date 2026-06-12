# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_4_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_993345e61dbc_0001: lines 1-4516
- chunk_0dcd0b065b48_0002: lines 4517-8506
- chunk_eade15da1103_0003: lines 8507-10252

## Synthesized Findings

### chunk_993345e61dbc_0001 lines 1-4516

# Chunk Research: chunk_993345e61dbc_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_4_1_sh_mask.h`  
Line range: 1-4516

## Scope

This chunk is the opening portion of the generated-style AMD BIF 4.1 register bitfield mask header. It contains the license block, include guard, and `#define` constants for register field masks and shifts. The covered definitions span top-level BIF aperture/configuration registers, interrupt/debug/coherency controls, SMBus and BACO controls, PCI configuration-space fields, PCIe capability/extended-capability fields, PCIe controller/link-training internals, strap/debug/performance counters, and the beginning of PB0 PHY/global/RX lane controls.

## APIs And Entry Points

- Public API surface is entirely preprocessor macros. There are no functions, structs, enums, inline helpers, or executable statements in this chunk.
- The header guard is `BIF_4_1_SH_MASK_H`.
- Each register field generally has a pair of macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`. Callers combine these with register-address macros from companion BIF headers and AMDGPU register access helpers to extract, compose, or update hardware fields.
- Basic BIF aperture/configuration macros include `MM_INDEX`, `MM_INDEX_HI`, `MM_DATA`, `BUS_CNTL`, `CONFIG_CNTL`, `CONFIG_MEMSIZE`, `CONFIG_F0_BASE`, `CONFIG_APER_SIZE`, `CONFIG_REG_APER_SIZE`, scratch registers, reset enables, and config-register access controls.
- Interrupt, debug, request-credit, coherency, and hang/flush interfaces include `INTERRUPT_CNTL`, `BIF_DEBUG_*`, `HDP_*_COHERENCY_FLUSH_CNTL`, `MASTER_CREDIT_CNTL`, `SLAVE_REQ_CREDIT_CNTL`, `GPU_HDP_FLUSH_REQ/DONE`, `SLAVE_HANG_*`, `GPU_GARLIC_FLUSH_REQ/DONE`, and `GARLIC_*` address/control registers.
- PCI/PCIe config-space macros cover standard IDs, command/status, BARs, ROM BAR, adapter/subsystem IDs, PM capability, MSI, PCIe capability, device/link capability/control/status, AER, VC, DSN, power budget, DPA, ACS, ATS, PRI/page-request, PASID, TPH, multicast, and LTR registers.
- PCIe implementation-specific register macros cover indexed access (`PCIE_INDEX`, `PCIE_DATA`, `_2` variants), PCIE/PCIEP debug words, controller controls, RX/TX controls, credit accounting, link-controller state/history, link speed/width/training/equalization, OBFF, LTR, PRBS, strap, and performance monitor fields.
- PB0 PHY macros begin at `PB0_GLB_CTRL_REG0` and run through global control/status/override, PLL, RX global, and RX lane 0-5 fields; the requested chunk ends after only the `PB0_RX_LANE5_CTRL_REG0__RX_BACKUP_5` mask/shift pair.

## Control Flow

There is no runtime control flow in this chunk. Compile-time behavior is limited to the include guard:

1. If `BIF_4_1_SH_MASK_H` is not defined, the header defines it.
2. The compiler/preprocessor sees a flat list of bitfield constants.
3. The closing `#endif` is outside this chunk because the source file continues beyond line 4516.

Runtime control flow is created by external driver code that includes this header and uses the masks/shifts in register reads, writes, polling loops, interrupt handling, power transitions, PCIe capability setup, or diagnostics.

## State And Data Flow

- This chunk defines symbolic views over 32-bit hardware register state. It does not allocate or mutate C storage.
- `_MASK` macros identify the relevant bits in a register word. `_SHIFT` macros identify the least significant bit position for right-shifting extracted values or left-shifting field values before masking.
- Full-register fields use `0xffffffff` masks with shift `0x0`, such as scratch registers, data windows, BIOS scratch words, BAR values, header logs, PRBS counters, and several PCIe data/status fields.
- Repeated lane/function groups encode array-like hardware layouts as separately named macros, for example `PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, `PCIE_STRAP_F0` through F7, `PCIE_PRBS_ERRCNT_0` through 15, `PB0_RX_LANE0_*` through the start of lane 5, and peer/BIOS scratch lists.
- State domains visible in this chunk include BIF register aperture state, bus enable/disable policy, VGA/ROM/PMI behavior, coherency flush requests and completions, BACO/power isolation, PCI config-space identity and capabilities, error reporting/masking/severity, link training/status/history, transaction credits, debug/PRBS/performance counters, strap-derived configuration, and PHY analog/PLL/RX override state.

## Dependencies

- The macros depend on AMD BIF 4.1 hardware register layout. Correctness is tied to the generated register database or ASIC specification used to create this header.
- Callers need companion address/offset headers in the same AMD register include tree, typically files with register addresses rather than `_MASK`/`__SHIFT` field definitions.
- Practical consumers are AMDGPU DRM driver code paths that use MMIO/PCI config access helpers and common bitfield helpers such as mask/shift operations.
- PCIe-related fields depend semantically on PCI Express capability and extended-capability layouts, but this header hard-codes bit positions rather than including generic PCI definitions.
- PB0/PCIEP/PHY definitions depend on internal AMD PHY/register naming; many fields only make sense with external hardware documentation or adjacent initialization code.

## Risks And Edge Cases

- Generated header risk: hand edits are fragile and can diverge from source register descriptions or be overwritten by regeneration.
- Incorrect pairing of a mask with the wrong shift or register can silently program reserved or control bits. This is high risk for power, reset, link training, AER, ATS/PASID/PRI, and PHY override fields.
- Some field names include repeated `MASK_MASK` suffixes, for example `BF_ANA_ISO_CNTL__BF_ANA_ISO_DIS_MASK_MASK` and PCIe error-mask fields. These appear intentional from the register-field names but can confuse searches and generated wrappers.
- Many macros represent writable control bits adjacent to status bits. External code must know whether fields are read-only, write-one-to-clear, sticky, strap-only, or reserved; this header does not encode access type.
- Full-width `0xffffffff` masks are untyped integer constants. In contexts with signed integer promotion or wider arithmetic, callers should use unsigned register variables and established helper macros.
- Repeated lane/function definitions invite off-by-one mistakes if external code tries to synthesize macro names or map them to arrays manually.
- The requested chunk cuts through an active PB0 lane macro group at line 4516, so lane 5 and subsequent lane definitions are incomplete here.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but closed in a later chunk.
- `PB0_RX_LANE5_CTRL_REG0` continues immediately after line 4516 with debug analog, scan, and power-state override fields, followed by lane 5 SCI status override fields.
- PB0 RX lane groups after lane 5, and likely additional PB0/TX/PHY register groups, are outside this chunk.
- The semantic consumers of these macros are not visible in this header. Driver code that programs BIF, PCIe, BACO, coherency flush, link training, or PHY state must be inspected separately to determine ordering constraints, reset sequencing, polling behavior, and access permissions.
- Companion register address headers are required to map these field definitions to actual MMIO/config offsets; this chunk only supplies field masks and shifts.


### chunk_0dcd0b065b48_0002 lines 4517-8506

# Chunk Research: chunk_0dcd0b065b48_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_4_1_sh_mask.h`, lines 4517-8506.

## Scope

This chunk is a generated-style register bitfield mask/shift section for AMD BIF 4.1 PCIe/PHY blocks. It contains only preprocessor `#define` constants; there are no functions, structs, enums, local variables, executable statements, or include directives in this range.

The range starts inside `PB0_RX_LANE5_CTRL_REG0`: the `RX_BACKUP_5` mask/shift pair is on lines 4515-4516 immediately before the chunk, while lines 4517-4522 contain the remaining fields for the same register. The range ends inside `PB0_PIF_PDNB_OVERRIDE_3`: only the TX PDNB enable/value fields are present on lines 8503-8506, and the RX/enable/power override fields continue after the chunk.

## APIs And Macro Surface

The public API provided by this chunk is a large set of C preprocessor constants following the local AMD register-header naming convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers combine these macros with register accessors and register address macros from companion BIF headers. Typical use is read-modify-write: clear a field with `&= ~FIELD_MASK`, then set encoded bits with `value << FIELD__SHIFT`.

Major register families in this chunk:

- `PB0_RX_LANE5` through `PB0_RX_LANE15`: lane-level RX control and SCI status override masks. Lane 5 is partial at chunk start; lanes 6-15 are complete in this range.
- `PB0_TX_GLB_*`: global TX control, lane skew, SCI status override, coefficient accept table, and TX override fields for PIF/PHY block 0.
- `PB0_TX_LANE0` through `PB0_TX_LANE15`: per-lane TX control, override, and SCI status override fields.
- `PB1_GLB_*`, `PB1_HW_DEBUG`, `PB1_STRAP_*`, `PB1_DFT_*`, `PB1_PLL_*`: global, debug, strap, DFT, and PLL register field definitions for PIF/PHY block 1.
- `PB1_RX_GLB_*` and `PB1_RX_LANE0` through `PB1_RX_LANE15`: RX global and per-lane control/status/override fields for block 1.
- `PB1_TX_GLB_*` and `PB1_TX_LANE0` through `PB1_TX_LANE15`: TX global and per-lane control/status/override fields for block 1.
- `PB0_PIF_*`: PIF control, pairing, powerdown, status, service-control, programmable-delay, and PDNB override fields for block 0.

Representative complete register groups and their line ranges:

- `PB0_TX_GLB_CTRL_REG0`, lines 4735-4758: TX timing, repeater reset values, stagger, clock gating, preset/coeff rounding, and frontend power behavior.
- `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG0`-`REG3`, lines 4853-5072: bit-per-entry coefficient accept table fields `ACCEPT_ENTRY_0` through `ACCEPT_ENTRY_109`.
- `PB1_GLB_CTRL_REG0`-`REG5`, lines 5769-5864: global backup, idle detect threshold, RX/TX bypass/debug selections, PLL display clock config, RX debug threshold bypasses, bandgap/debug controls, and RX APU debug controls.
- `PB1_GLB_SCI_STAT_OVRD_REG0`-`REG4`, lines 5865-6002: SCI update-ignore bits plus impedance, lock, mode, and frequency-divider status/override fields grouped by lane ranges 0-3, 4-7, 8-11, and 12-15.
- `PB1_PLL_RO_GLB_CTRL_REG0`, lines 6229-6274: ring-oscillator PLL global power, reset, startup, reference, calibration, and debug controls.
- `PB1_RX_GLB_CTRL_REG0`-`REG8`, lines 6445-6598: RX global DLL/LEQ/DFE/ELI/idle-detect/debug controls.
- `PB0_PIF_CNTL`, lines 8095-8142: serial config, FIFO resets, PHY command modes, RX detect behavior, DIVINIT, PLL binding, timing fields, lane RX enable gating, ramp wait, and RX-detect response mode.
- `PB0_PIF_SC_CTL`, lines 8301-8362: service-control operation bits, phase bits, and per-lane resume bits for lanes 0-15.

## Control Flow

There is no direct control flow in this chunk. The "control" effect is indirect: driver code uses these constants when manipulating hardware registers. Several fields imply sequencing state machines or control operations, for example:

- `PB0_PIF_SC_CTL__SC_*` fields select service-control operations such as calibration, RX detect, L1/L0 transitions, speed change, phases, and per-lane resume.
- `PB0_PIF_CNTL2__*_PRG_EN` fields enable programmable delay sources declared by `PB0_PIF_PRG0` through `PB0_PIF_PRG7`.
- Per-lane `*_OVRD_*_EN` plus `*_OVRD_*_VAL` fields use paired enable/value semantics: the enable bit determines whether the corresponding forced value affects hardware state.
- Global SCI status override fields use update-ignore bits (`IGNR_*_SCI_UPDT_*`) before exposing status-like values such as impedance, DLL lock, mode, frequency divider, power state, and coefficients.

One visible in-tree usage of this chunk's BIF 4.1-compatible field shape is in `sources/linux/drivers/gpu/drm/amd/amdgpu/si.c`, where `PB0_PIF_CNTL__LS2_EXIT_TIME_MASK` and `PB0_PIF_CNTL__LS2_EXIT_TIME__SHIFT` are used to clear and optionally set LS2 exit timing during a PIF PHY register update.

## State Modeled By The Macros

The chunk models hardware state rather than software state. Important state categories include:

- RX lane state: power state (`RXPWR_n`), electrical idle detect enable, preset hints, figure-of-merit controls, analog debug selection, boundary-scan enable, and power-safety override bits.
- TX lane state: TX power (`TXPWR_n`), margin/de-emphasis/coefficient status, PRBS/debug controls, data/clock/driver/frontend power override value/enable pairs, and lane skew controls.
- Global TX state: repeater reset values per PCIe generation, data clock gating, preset table bypass, coefficient rounding policy, coefficient accept table entries, and TX driver/impedance overrides.
- Global RX/PLL state: RX debug thresholds, DFE/LEQ/DLL controls, analog/bandgap debug selectors, PLL power/reset/calibration controls, and RO/LC PLL status override fields.
- Strap state: boot/configuration strap fields for global, TX, RX, PLL, and pin controls.
- PIF state: serial configuration, lane pairing for x2/x4/x8/x16 groupings, powerdown policy per lane group, programmable service/ramp/detect timings, service-control phase/resume bits, per-lane serial config disable bits, TX PHY status bits, and PDNB/RXEN/TXPWR/RXPWR overrides.

## Dependencies

This chunk depends on the rest of the generated register header set for useful interpretation:

- Register address macros such as `ixPB0_PIF_CNTL` are defined in companion BIF register offset headers, not in this range.
- Higher-level register accessors such as `RREG32_PCIE_PORT`, `si_pif_phy0_rreg`, and `si_pif_phy0_wreg` live in AMDGPU driver code, not in this header.
- Adjacent chunks are required for complete register records at both boundaries: `PB0_RX_LANE5_CTRL_REG0` begins before line 4517, and `PB0_PIF_PDNB_OVERRIDE_3` continues after line 8506.
- Sibling ASIC-version headers (`bif_3_0_sh_mask.h`, `bif_5_0_sh_mask.h`, etc.) define similar macro names with version-specific field availability and formatting. Consumers must include the header matching the active ASIC generation.

## Risks And Edge Cases

- Because the file is generated-style macro data, manual edits are high risk. A typo in either mask or shift silently corrupts hardware register programming.
- Boundary splits are easy to mishandle in chunked analysis. `PB0_RX_LANE5_CTRL_REG0` and `PB0_PIF_PDNB_OVERRIDE_3` are incomplete in this range.
- Some repeated register layouts are patterned across 16 lanes. Copy/paste or generation errors would likely be subtle, especially lane-number suffix mismatches.
- Several masks use high bits up to `0x80000000`. These constants are unsuffixed hexadecimal integers, so downstream use should avoid signedness-sensitive arithmetic and should generally operate on unsigned register values.
- Value fields are not self-validating. For example, 3-bit power/timing fields and 18-bit programmable delay fields rely on callers to pre-mask or otherwise supply values within the field width before shifting.
- Enable/value pairs must be used consistently. Setting an override value without setting its matching override-enable bit may be intentionally inert; setting enable bits accidentally may force PHY state.
- The chunk contains odd-looking generated names with doubled/tripled underscores, such as `STRAP_RX_TRK_MODE_0__MASK` and `STRAP_RX_TRK_MODE_0___SHIFT`. These are part of the exported macro surface and should not be normalized without checking all users.

## Unresolved Cross-Chunk References

- Lines 4515-4516 before this chunk define `PB0_RX_LANE5_CTRL_REG0__RX_BACKUP_5_MASK` and `PB0_RX_LANE5_CTRL_REG0__RX_BACKUP_5__SHIFT`, completing the register that begins before the requested range.
- Lines after 8506 complete `PB0_PIF_PDNB_OVERRIDE_3` with RX PDNB, RXEN, TXPWR, and RXPWR override enable/value fields, and then continue into subsequent `PB0_PIF_PDNB_OVERRIDE_n` registers.
- This chunk includes only `PB0_PIF_*` definitions near the end. Corresponding `PB1_PIF_*` definitions are expected elsewhere in the file and are needed for code paths that program PHY block 1, as shown by nearby `si.c` logic using `PB1_PIF_CNTL`.
- Register offset definitions (`ix...`) and any semantic documentation for field encodings are outside this chunk, so exact numeric meanings for encoded fields such as power states, modes, coefficient IDs, PLL states, and service-control phases remain unresolved here.


### chunk_eade15da1103_0003 lines 8507-10252

# Chunk Research: chunk_eade15da1103_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_4_1_sh_mask.h`
Line range: 8507-10252

## Scope

This chunk is the tail section of the BIF 4.1 shift/mask header. It contains only C preprocessor `#define` constants for hardware register bit masks and bit shifts; there are no functions, types, structs, enums, storage definitions, or executable statements. The chunk also includes the final `#endif /* BIF_4_1_SH_MASK_H */`.

The visible definitions cover the end of PB0 PIF per-lane fields, the PB1 PIF register field set, and final global BIF/RFE reset, power, clock, lane counter, and impedance calibration controls.

## APIs And Data Defined

- The API surface is macro-only. Each field is exposed as a pair named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The chunk starts in the middle of `PB0_PIF_PDNB_OVERRIDE_3`; line 8507 begins at `TX_PDNB_OVERRIDE_EN_3`, while the preceding chunk contains earlier fields for the same register group.
- `PB0_PIF_PDNB_OVERRIDE_3..15` define per-lane TX/RX powerdown override enable/value fields, RX enable override fields, and TX/RX power override fields. Lane 3 is partial in this chunk; lanes 4-15 are complete here.
- `PB0_PIF_SEQ_STATUS_0..15` define per-lane sequencer status bits for calibration, RX detect, L1/L0s/L0 transitions, speed change, and phase.
- `PB1_PIF_SCRATCH`, `PB1_PIF_HW_DEBUG`, and `PB1_PIF_TXPHYSTATUS` expose scratch, 16 one-bit hardware debug fields, and 16 one-bit TX PHY status fields.
- `PB1_PIF_PRG0..7` expose programmable timing fields such as RX-detect sample time, PLL ramp-up time, service step delays, speed-change delays, and LS2 exit time.
- `PB1_PIF_CNTL`, `PB1_PIF_CNTL2`, `PB1_PIF_PAIRING`, `PB1_PIF_SC_CTL`, and `PB1_PIF_SC_CTL2` expose PIF control, lane pairing, sequence-control, and per-lane serial-config disable fields.
- `PB1_PIF_PWRDOWN_0..3` define power-state, PLL ramp-up, clock-gating, and PLL power override fields for grouped powerdown controls.
- `PB1_PIF_PDNB_OVERRIDE_0..15` and `PB1_PIF_SEQ_STATUS_0..15` mirror the PB0-style per-lane override and sequencer-status macro families for PB1.
- Final BIF/RFE groups include snoop control, warm/soft/imp resets, client/master soft-reset triggers, powerdown command/status, master command timeout status, MMCFG routing, impedance override/control/readback, continuous calibration period, OBFF/refclock/lane-counter controls, reset enables, TX clock switching timers, BACO misc bits, reset status/control, and RFE misc access-mode bits.

## Control Flow

There is no direct control flow in this range. Runtime behavior is provided by driver code that includes this header and uses these masks/shifts during register reads, writes, polling, and read-modify-write sequences.

The implied control paths are hardware state-machine oriented:

- PIF sequence status macros let consumers test whether each lane is in calibration, RX detect, L1/L0 transition, speed change, or a phase value.
- PIF override macros let consumers force TX/RX powerdown, RX enable, TX power, and RX power values on a lane-by-lane basis.
- PB1 control and programmable timing macros configure RX detect, PLL ramp-up, LS2 exit, service delays, speed-change delays, lane pairing, PLL binding, FIFO resets, and staggered RX behavior.
- Reset and powerdown macros configure which BIF/RFE clients or masters reset or power down, then let consumers observe status and timeout bits.
- Impedance calibration macros configure sampling windows, thresholds, force/reset behavior, RX/TX adjust values, lock/readback bits, ambiguity flags, and calibration completion status.

## State And Data Effects

- The chunk itself has no C state and causes no side effects at compile time except defining macro names.
- The macros describe mutable hardware register state. Writes through these fields can affect PCIe/BIF link training, lane power state, PLL power, RX detection, refclock behavior, reset propagation, function-level reset handling, and analog impedance calibration.
- Read-only or status-like fields visible in naming include sequence status, TX PHY status, powerdown status, master timeout status, reset-done status, impedance lock/readback/ambiguity bits, and calibration done.
- Enable/value pairs are common. For example, override fields typically require an `*_OVERRIDE_EN_*` bit plus an associated `*_OVERRIDE_VAL_*` field; using only one side can leave hardware-controlled behavior unchanged or force an unintended value.
- Several fields are per-lane or per-lane-pair. Correct state interpretation depends on matching the lane suffix in the macro name to the lane or lane group addressed by the corresponding register.

## Dependencies

- This header depends on its companion register-address header for register offsets. The macros here name fields but do not provide addresses or accessors.
- Consumers generally depend on AMDGPU register helper macros or functions that combine masks and shifts into register values and perform MMIO access.
- The field names depend on generated AMD ASIC register naming conventions: `PB0`/`PB1` distinguish PIF instances, suffixes `0..15` identify lanes, and `_pd`/`_pu` distinguish pull-down and pull-up impedance TX controls.
- The final `#endif` closes an include guard that begins outside this chunk, so this range is not a standalone header fragment.

## Risks And Invariants

- Boundary risk: the chunk starts mid-register group at `PB0_PIF_PDNB_OVERRIDE_3`; a merged report must combine this with the previous chunk for the full lane-3 override field set.
- Macro naming is the contract. Renaming or changing case can break generated driver code or hand-written callers that reference exact register-field names.
- Mask/shift pairs must stay aligned. A wrong shift for a correct mask, or vice versa, silently corrupts register programming.
- Repeated per-lane families are easy to edit incorrectly. Lane suffixes, bit positions, and PB0/PB1 instance prefixes must remain consistent.
- Many fields control reset, power, PLL, refclock, RX detect, and impedance behavior. Incorrect writes can destabilize PCIe link training, prevent device wake/reset completion, or miscalibrate analog PHY settings.
- Some masks intentionally leave gaps or reserved bits. Consumers must preserve unrelated bits during read-modify-write operations rather than assigning whole registers from these field masks alone.
- `BIF_RESET_EN` packs many reset enables and delay selectors into one register. Combining function-level reset enables, global reset enables, and delay fields without understanding hardware sequencing is high risk.

## Unresolved Cross-Chunk References

- The beginning of `PB0_PIF_PDNB_OVERRIDE_3` is before line 8507.
- Earlier PB0 control, pairing, powerdown, programmable timing, and status definitions are outside this chunk.
- The register offset definitions for every macro group are in companion headers outside this file range.
- Actual consumers that read/write these fields are outside this header; this chunk alone does not show which fields are programmed by AMDGPU for BIF 4.1 hardware.
- Hardware reset, power, and impedance sequencing rules are not documented in this macro-only chunk and must be inferred from surrounding driver code or ASIC register specifications.

