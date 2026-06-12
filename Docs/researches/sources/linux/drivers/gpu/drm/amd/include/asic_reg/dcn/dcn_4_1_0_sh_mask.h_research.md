# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d91473e2dc09_0001: lines 1-2382
- chunk_da87ae7fe1d6_0002: lines 2383-4888
- chunk_7a237e528950_0003: lines 4889-7560
- chunk_fbe957f1121d_0004: lines 7561-10075
- chunk_f54a18994864_0005: lines 10076-12613
- chunk_237fe35152f6_0006: lines 12614-15152
- chunk_36b33e7a3d10_0007: lines 15153-17713
- chunk_5d080f9b58d1_0008: lines 17714-20202
- chunk_b74a5ab6c016_0009: lines 20203-22666
- chunk_0c49f05abcc6_0010: lines 22667-25168
- chunk_5985611e1bcd_0011: lines 25169-27741
- chunk_f2d809654dc4_0012: lines 27742-30211
- chunk_2848bb3794ce_0013: lines 30212-32651
- chunk_28bd3ccf64a6_0014: lines 32652-35058
- chunk_e97bbf1a7db9_0015: lines 35059-37477
- chunk_f7626eb4b5b7_0016: lines 37478-39905
- chunk_c81003cf503a_0017: lines 39906-42419
- chunk_ae7a9b53e82b_0018: lines 42420-44880
- chunk_dbb82cdc53d4_0019: lines 44881-47321
- chunk_b3a1d3871434_0020: lines 47322-49716
- chunk_e90efdc93497_0021: lines 49717-52203
- chunk_d131c6499904_0022: lines 52204-54618
- chunk_265ae6b6ca2f_0023: lines 54619-57464
- chunk_eee9fb322239_0024: lines 57465-59966
- chunk_cb19a5ba1824_0025: lines 59967-62332
- chunk_aa820a42715e_0026: lines 62333-64603
- chunk_61bf1ae61935_0027: lines 64604-67011
- chunk_0dbc75c9bad2_0028: lines 67012-69402
- chunk_bb02ede8b887_0029: lines 69403-71793
- chunk_bb93c620c309_0030: lines 71794-74207
- chunk_c1d71a3c304b_0031: lines 74208-76622
- chunk_298a7dd7b22d_0032: lines 76623-79091
- chunk_6627c3d3445f_0033: lines 79092-81535
- chunk_ed0115765eb3_0034: lines 81536-83926
- chunk_c8056c905503_0035: lines 83927-86341
- chunk_254b28a29892_0036: lines 86342-88724
- chunk_3466b396c1d2_0037: lines 88725-91120
- chunk_eb327814c072_0038: lines 91121-93520
- chunk_e0b1aae250f9_0039: lines 93521-95940
- chunk_b3b04d3210e0_0040: lines 95941-98384
- chunk_a709841f9853_0041: lines 98385-100865
- chunk_1e451807ae6a_0042: lines 100866-103253
- chunk_a0a51d1f4fae_0043: lines 103254-105671
- chunk_592f5db8da9d_0044: lines 105672-108056
- chunk_df5fd15ac3f9_0045: lines 108057-110447
- chunk_a55c36e0d1da_0046: lines 110448-112840
- chunk_d0a1c7d173de_0047: lines 112841-115262
- chunk_3213e089b4f8_0048: lines 115263-117690
- chunk_ea26930afa83_0049: lines 117691-120163
- chunk_4220addbc7e0_0050: lines 120164-122580
- chunk_2ea5da2cc76a_0051: lines 122581-124984
- chunk_3c02fc3857ab_0052: lines 124985-127385
- chunk_351cf64a43ec_0053: lines 127386-129786
- chunk_36f85ec5fff9_0054: lines 129787-132176
- chunk_3d2b0033bce5_0055: lines 132177-134582
- chunk_777145be6bf1_0056: lines 134583-137008
- chunk_c4ce2d909950_0057: lines 137009-139456
- chunk_dac8278d42f3_0058: lines 139457-141916
- chunk_9d7656e5d3f1_0059: lines 141917-144310
- chunk_8df2f195cee6_0060: lines 144311-145870

## Synthesized Findings

### chunk_d91473e2dc09_0001 lines 1-2382

# Chunk Research: chunk_d91473e2dc09_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 1-2382

## Scope

This chunk is the opening slice of the generated DCN 4.1.0 shift/mask header. It opens the `_dcn_4_1_0_SH_MASK_HEADER` include guard and defines preprocessor constants for register bit positions and bit masks.

The range is data-only C preprocessor content. It contains no structs, functions, enums, inline helpers, or executable statements. Visible address blocks cover DCCG clocking and DTO fields, empty DC perfmon block markers, DMU FGSEC security fields, DMU RBBMIF timeout/status fields, and the beginning of the DMU IHC interrupt status/destination field map. The requested range ends inside `DCPG_INTERRUPT_DEST2`, after the first visible mask definition for domain 16 power-up destination.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants provide field bit offsets, usually in hexadecimal bit-position form such as `0x0`, `0x10`, or `0x1f`.
- `_MASK` constants provide 32-bit field masks with an `L` suffix, including narrow one-bit masks, packed multi-bit fields, and full-width data fields such as `0xFFFFFFFFL`.
- Lines 1-2382 contain 2,178 visible `#define` directives, including the include guard. The chunk contains 179 visible register comment markers.
- The API is intended to be paired with `dcn_4_1_0_offset.h`; offset macros identify registers while this header identifies the fields inside those registers.

Major visible register families include:

- DCCG clock and DTO controls: `DENTIST_DISPCLK_CNTL`, PHY PLL pixel-clock resync controls for PHY PLL A-G, DP DTO enable/phase/modulo fields, DSCCLK/DPPCLK DTO params and DB-enable controls, DPSTREAMCLK, DTBCLK, HDMISTREAMCLK, HDMI character clocks, AOMCLK, REFCLK/DPREFCLK, DISPCLK/DPPCLK clock gating delays, and DISPCLK frequency-ramp/error-detect fields.
- DCCG gate, reset, and status registers: `DCCG_GATE_DISABLE_CNTL` through `DCCG_GATE_DISABLE_CNTL6`, `DCCG_SOFT_RESET`, `DCCG_GLOBAL_FGCG_REP_CNTL`, `DC_MEM_GLOBAL_PWR_REQ_CNTL`, `DCCG_DISP_CNTL_REG`, CAC status registers, force symbol-clock disable, PSP force-on, and test-clock selection.
- Pixel and OTG-related clock fields: `OTG0_PIXEL_RATE_CNTL` through `OTG5_PIXEL_RATE_CNTL`, corresponding PHYPLL pixel-rate controls, `OTG_PIXEL_RATE_DIV`, DIO FIFO error/status fields, and per-OTG DP DTO enable/status controls.
- DCCG VSYNC counter and interrupt fields: VSYNC latch values for OTG0-OTG5, `DCCG_VSYNC_CNT_CTRL`, `DCCG_VSYNC_CNT_INT_CTRL`, and DCCG latch interrupt destination fields.
- DMU security and RBBMIF fields: `SECURE_GROUP0_CONFIG` through `SECURE_GROUP7_CONFIG`, `SECURE_INTERRUPT0_INFO0/1`, `DMCUB_RBBMIF_SEC_CNTL`, RBBMIF timeout configuration/status, timeout disable bits for clients 0-39, and RBBMIF invalid-access/status flags.
- IHC GPU timer and interrupt status chain: GPU timer start/read fields, `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE25`, plus destination registers for DCCG, DMU, DMU2, DCPG, and the start of DCPG2.

## Control Flow

There is no runtime control flow in this chunk. The constants influence runtime behavior only through macro expansion in DCN 4.1.0 display code.

The typical consuming flow is:

1. A DCN 4.1.0 implementation includes both `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Register-field helper macros paste register and field tokens into the names defined here.
3. The matching offset header supplies the MMIO register address, while this header supplies the shift and mask used to read, write, or update a specific field.
4. AMD display helper code then performs MMIO reads/writes or masked updates against clock, interrupt, security, timeout, power, and reset registers.

Incorrect shift or mask values can therefore change later control flow indirectly: polling a done bit may wait on the wrong bit, a write may enable/disable the wrong clock gate, or interrupt routing code may acknowledge or mask the wrong interrupt source.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants define compile-time field layout for hardware MMIO registers.
- Consumer writes can affect display clock dividers, DTO phases/modulos, clock gate disable bits, soft resets, audio DTO source/phase/module state, PHY pixel-clock resync enables, OTG pixel-rate controls, VSYNC latch/counter control, DMU security policy, RBBMIF timeout behavior, interrupt status acknowledgement/masking, and interrupt destination routing.
- Consumer reads can observe status bits such as clock-change done toggles, DTO enable status, DIO FIFO errors, CAC status, RBBMIF timeout/invalid-access state, GPU timer values, and chained display interrupt status.
- Several fields are full-width data payloads rather than packed subfields, for example DTO phase/modulo, CAC status, VSYNC latch values, and GPU timer read/latch values.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` is the matching register-offset header. This chunk supplies field layouts but not register addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes this header for DCN 4.0.1/4.1.0 resource register setup.
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c` includes this header for clock-manager register field access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c` includes this header for interrupt source/status mapping.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c` includes this header for DMUB-facing register field definitions.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c` and `hw_factory_dcn401.c` also include it for GPIO-related register translation/factory setup.
- The actual accessor macros and MMIO helpers are outside this chunk, in AMD display register helper infrastructure and the DCN401 implementation files that include the generated headers.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can compile cleanly while targeting the wrong hardware field.
- The naming convention is part of the API. Token-pasting consumers depend on exact register and field spellings, including generated spellings such as `SEC_INT_SROUCE_ID`, `DCCG_AUDIO_DTO0_MODULE`, and awkward names like `RBBMIF_TIMEOUT_MASK_MASK`.
- `_SHIFT` and `_MASK` macros must remain paired for each field. This chunk ends mid-register, so chunk-local validation must not treat the visible `DCPG_INTERRUPT_DEST2` imbalance as a whole-file error.
- Some fields intentionally share the same shift and mask. For example, `DCCG_VSYNC_CNT_INT_CTRL` defines interrupt status and interrupt clear names at the same bit positions, reflecting read/clear semantics in one register.
- One-bit enable, status, clear, and mask fields often sit next to multi-bit source-select or count fields. Replacing a masked update with an unmasked write in consuming code would be high risk because many unrelated controls share the same 32-bit register.
- Full-width `0xFFFFFFFFL` fields should be treated as complete register payloads; applying additional shift/mask assumptions can truncate DTO, timer, latch, or status values.
- This generated header opens an include guard in this chunk but the closing `#endif` is far later in the full file, so lines 1-2382 are not a standalone compilable header.
- The empty `dcperfmon0`, `dcperfmon1`, and `dmu_dcperfmon` address-block markers are not dead code in this context; they preserve generated block ordering even though no field macros appear under them in this slice.

## Unresolved Cross-Chunk References

- The remainder of `DCPG_INTERRUPT_DEST2` begins immediately after line 2382, including masks for domains 17-25 and power-down destination fields.
- Later interrupt destination families visible in the full file, such as MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG, I2C/DDC/HPD, HDCP, DIO/DCIO, AZ, AUX, DSC, and HPO destinations, are outside this requested range.
- The closing include guard and most of the full 145,870-line generated mask header are outside this chunk.
- Register addresses, base indexes, and absolute MMIO calculation require the matching `dcn_4_1_0_offset.h` and consumer helper macros.
- Runtime semantics for individual field values, such as enumerated source-select meanings or exact interrupt clear behavior, require hardware documentation or the DCN401 consumer code; this chunk only exposes bit positions and masks.


### chunk_da87ae7fe1d6_0002 lines 2383-4888

# Chunk Research: chunk_da87ae7fe1d6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 2383-4888

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask register-field header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `DCPG_INTERRUPT_DEST2` field list, after the corresponding `__SHIFT` definitions for that register have already appeared in the previous chunk. It ends inside `MCIF_WB_BUF_1_STATUS`, before the following `MCIF_WB_BUF_1_STATUS2` and later MCIF writeback definitions. Within the range there are 2,145 `#define` directives: 1,065 `__SHIFT` field-position macros and 1,080 `_MASK` bit-mask macros.

Visible address blocks and register groups cover interrupt destination routing, DMU/DCPG power and clock controls, DMCUB memory/mailbox/interrupt registers, DWB top-level and color-pipeline fields, and the beginning of MCIF writeback buffer manager fields.

## APIs And Data Defined

- The public API is a set of generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the bit position of a field within a hardware register.
- `_MASK` macros define the field's bit mask, usually a `0x...L` integer literal.
- These constants are consumed by token-pasting register helpers such as `FN(reg, field)`, `FD(reg##__##field)`, `DMUB_SF(reg, field)`, `SF(reg, field, mask_sh)`, and related `REG_GET`/`REG_UPDATE`/IRQ table macros.

Major field families visible in this chunk include:

- Interrupt destination registers for `MMHUBBUB`, `WB`, `DCHUB`, `MPC`, `OPTC`, `OTG0` through `OTG5`, `DIG`, `I2C_DDC_HPD`, `HDCP`, `DIO`, `DCIO`, `HPD`, `AZ`, `AUX`, `DSC`, and `HPO`. These map display, audio, HPD, AUX, HDCP, writeback, hub, timing generator, and encoder interrupt sources into destination bits.
- `DCPG_INTERRUPT_DEST2` tail masks for domains 16-25 power-up and power-down destination fields. The matching shifts are outside this chunk.
- DMU miscellaneous controls: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, SMU interrupt control, deep-sleep force controls, and LONO clock-gating delay controls.
- DCPG domain power-gating config/status fields for domains 0-3, 16-19, and 22-25, plus DCPG interrupt status/control fields grouped across three registers.
- DMCUB region, memory-window, interrupt, security, mailbox, scratch, timer, GPINT, fault-address, and host-interrupt fields. This includes `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`, `DMCUB_INTERRUPT_TYPE`, register inbox/outbox status/message fields, `DMCUB_CNTL`, `DMCUB_SEC_CNTL`, and `HOST_INTERRUPT_CSR`.
- DWB top and DWBCP fields: DWB clock enable, memory power, frame-capture window and source geometry, update locking, CRC control/value/mask fields, output formatting, overflow status/counters, soft reset, HDR multiplier, gamut remap mode/coefficients, output gamma control, LUT index/data/control, and RAM A/RAM B piecewise-region descriptors.
- MCIF writeback start: buffer-manager software control/status, luma/chroma pitch, and the first buffer status register fields through `MCIF_WB_BUF_1_STATUS__MCIF_WB_BUF_1_DISABLE_MASK`.

## Control Flow

There is no runtime control flow in this header slice. Runtime effects occur only after other C code includes this generated header and uses its constants to build field descriptors.

The normal consuming flow is:

1. A DCN 4.1.0 implementation includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h` header.
2. Register-list macros paste register and field names into symbols such as `DMCUB_INTERRUPT_ENABLE__DMCUB_GPINT_IH_INT_EN__SHIFT` and `DMCUB_INTERRUPT_ENABLE__DMCUB_GPINT_IH_INT_EN_MASK`.
3. The resulting shift/mask values populate register-shift and register-mask tables, or are passed through register helper macros.
4. Runtime code reads, writes, or updates MMIO registers using those tables.

Examples of visible consumers outside this chunk include DCN 4.1.0 DMUB code toggling `DMCUB_INTERRUPT_ENABLE.DMCUB_GPINT_IH_INT_EN` and acknowledging `DMCUB_INTERRUPT_ACK.DMCUB_GPINT_IH_INT_ACK`, DCN 4.1.0 IRQ code mapping `DMCUB_OUTBOX1_READY_INT_EN/ACK`, shared MMHUBBUB writeback code using `MCIF_WB_BUFMGR_SW_CONTROL` and `MCIF_WB_BUFMGR_STATUS` fields, and DWB color-management code using `DWB_OGAM_CONTROL` and related LUT fields.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe hardware state layout for later MMIO access.
- Hardware state affected by consumers includes interrupt routing and acknowledgement, power-gating domains, display clock/deep-sleep controls, DMCUB firmware communication, DMCUB fault/status reporting, DWB frame-capture/output formatting/CRC/gamma/gamut state, and MCIF writeback buffer-manager state.
- For one-bit fields, the shift and mask are usually direct powers of two. Multi-bit fields encode widths and positions, such as `DMU_CLK_CNTL__DMCUB_DMCUBCLK_SRC_SEL_MASK`, DWB window geometry masks, DMCUB address masks, OGAM LUT/region masks, and MCIF current-line/buffer-tag masks.
- Some field names contain words like `MASK`, `ACK`, `STATUS`, `CURRENT`, or `CLEAR` as hardware-field names. These are semantic fields, not metadata about this generated file.

## Dependencies

- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; it supplies register offsets and base indexes for the registers whose fields are described here.
- DCN 4.1.0 DMUB code includes this header through `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c` and `dmub_dcn401.h`.
- DCN 4.1.0 IRQ setup includes this header through `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`.
- Shared display helpers in `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h` define token-pasting field access patterns such as `FN(reg_name, field)` and depend on exact generated names.
- Shared DWB and MMHUBBUB/writeback modules consume fields visible here, including `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.h`, `dcn30_dwb_cm.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h`.
- The authoritative hardware register database or generator is not present in this chunk; this header is a generated output and should be treated as an ASIC contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong shift or mask can compile cleanly while causing reads or writes to target the wrong bits in a hardware register.
- Register and field names are part of the API. Token-pasting consumers require exact spelling, instance numbers, and suffixes.
- Shift/mask pairs must remain semantically paired. This chunk starts with masks whose shifts are in the previous chunk, so chunk-local validation must account for cross-boundary pairs.
- Several field names intentionally end with `_MASK` as part of the hardware field name, producing macros like `DCPG_INTERRUPT_CONTROL_1__DOMAIN0_POWER_UP_INT_MASK_MASK` and `DWB_OVERFLOW_STATUS__DWB_DATA_OVERFLOW_MASK_MASK`. These doubled suffixes are expected in generated AMD register headers.
- Interrupt field groups are regular but not interchangeable. `ENABLE`, `ACK`, `STATUS`, and `TYPE` fields for DMCUB interrupts often share bit positions, but they belong to distinct registers with different side effects.
- Repeated instance blocks such as `OTG0` through `OTG5`, DCPG domains, DMCUB region windows, and OGAM RAM A/B regions rely on consistent instance numbering. Copying a field across instances can target the wrong pipe, domain, mailbox, or LUT RAM.
- DWB OGAM region fields encode LUT offsets and segment counts for many region pairs. Width or position mistakes can corrupt color conversion rather than failing at compile time.
- MCIF writeback fields control buffer selection, locks, interrupt enables, overrun reporting, and active/disabled status. Incorrect masks can affect writeback capture synchronization or error handling.
- The header is not standalone at this range. The include guard opens earlier and closes much later in the full file.

## Unresolved Cross-Chunk References

- Lines before 2383 contain the include guard, earlier DCN 4.1.0 field groups, and the `DCPG_INTERRUPT_DEST2__...__SHIFT` macros paired with the initial masks visible here.
- Lines after 4888 continue `MCIF_WB_BUF_1_STATUS`, add `MCIF_WB_BUF_1_STATUS2`, later MCIF writeback buffer registers, and the rest of the generated DCN 4.1.0 field map.
- Absolute register addresses cannot be resolved from this chunk alone; they require `dcn_4_1_0_offset.h` plus base-address macros used by each consumer.
- Runtime semantics for interrupt ordering, DMCUB mailbox protocols, DWB programming sequences, and writeback buffer ownership live in implementation files outside this header.
- The generator inputs that explain reserved gaps, missing domains, field widths, and block ordering are outside the repository slice visible here.


### chunk_7a237e528950_0003 lines 4889-7560

# Chunk Research: chunk_7a237e528950_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 4889-7560

## Scope

This chunk is a generated AMD DCN 4.1.0 shift/mask header slice. It contains C preprocessor `#define` constants for register bitfield shifts and masks, grouped by comment labels and `addressBlock` markers. It has no functions, structs, enums, inline helpers, executable statements, or include-guard transitions in this range.

The slice starts in the middle of the `MCIF_WB_BUF_1_STATUS` mask group, after the corresponding shift definitions and earlier masks were emitted in the previous chunk. It ends in the middle of `HUBPREQ0_DCN_CUR1_TTU_CNTL0`, with only the `REFCYC_PER_REQ_DELIVERY` shift visible before the remainder continues in the next chunk.

Visible hardware areas include MCIF writeback buffer status/address/control fields, MMHUBBUB warmup and memory-power controls, HDA/Azalia controller and codec fields, DCHUBBUB arbitration/watermark/VM/return-path fields, HUBP0 surface/request/cache/MALL controls, and the start of HUBPREQ0 surface-address/flip/TTU fields.

## APIs And Data Defined

- The public API surface is macro-only: names follow `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,057 visible `#define` lines covering about 480 register labels. Each field generally appears as a shift constant and a mask constant; chunk boundaries create partial exceptions.
- Mask constants use `L`-suffixed hexadecimal literals such as `0x00000001L`, `0xFFFFFFFFL`, and `0xF0000000L`. Shift constants use small hexadecimal bit positions such as `0x0`, `0x10`, and `0x1f`.
- These macros are intended for AMD display register helper macros such as `SF(...)`, `REG_GET`, `REG_SET`, `REG_UPDATE`, and table-building code that paste register and field tokens into the shift/mask names.

Major visible register families:

- `MCIF_WB_*`: writeback buffer status, buffer manager status/control, Y/C buffer addresses and high address bits, luma/chroma sizes, resolutions, arbitration control, p-state/security/self-refresh/clock-gater controls, VMID control, and timing-to-urgent fields.
- `MMHUBBUB_*` and `WBIF0_*`: warmup configuration/status/base/region fields, MMHUBBUB min TTO/control/client ID, SMU watermark control, WBIF misc/outstanding counters, memory power state/status, clock gating, soft reset, and DMU interface error status.
- `AZALIA_*`, `AZF0STREAM*`, `AZF0ENDPOINT*`, and `AZF0INPUTENDPOINT*`: HDA/Azalia clocking, DTO, DMA, CRC, soft reset, memory power, root codec parameters and controls, stream index/data windows 0-15, endpoint index/data windows 0-7, and input endpoint index/data windows 0-7.
- `DCHUBBUB_ARB_*`: outstanding request limits, saturation/QoS force, DRAM state control, USR retraining, A/B watermark sets for urgency, self-refresh, UCLK/FCLK p-state changes, fractional urgent bandwidth, watermark change control, MALL control, timeout enable, and global timer control.
- `DCHUBBUB_*` non-arbitration groups: surface check addresses, VTG controls, soft reset, clock/DCFCLK control, performance measurement controls, control/status, timeout detection/interrupts, SDPIF configuration/security/noalloc/datafetch/rate-limit fields, memory power, MCACHE invalidation, return-path CRC/DCC/compbuf/DET/debug fields, and decomp/status fields.
- `DCN_VM_*`: framebuffer/AGP/local HBM aperture fields, VM request physical fields, local HBM lock control, contexts 0-15 page table depth/block-size/base/start/end fields, default address fields, and VM fault control/status/address fields.
- `HUBP0_*`: surface format, address and tiling configuration, viewport geometry for primary/secondary and chroma planes, request size configuration, hubp control/status bits, clock gating/status, VMPG/MALL/subVP/MCACHE ID configuration, measurement windows, and MALL status.
- `HUBPREQ0_*`: surface pitch, VMID, primary/secondary Y/C addresses, surface control, flip control/interrupt/status fields, in-use and earliest-in-use address/VMID fields, expansion modes, TTU QoS/global controls, and TTU delivery controls for surface/cursor streams.

## Control Flow

There is no direct runtime control flow in this chunk. The effective flow is compile-time token binding followed by runtime MMIO access in other display driver code:

1. A DCN 4.1.0 implementation file includes this generated shift/mask header together with the matching register offset header.
2. Register table macros or field macros paste a register token and field token into these `__SHIFT` and `_MASK` names.
3. Runtime helpers read, write, or update MMIO registers using the offset from the companion header and the bitfield geometry from this header.
4. Hardware state changes occur in the consuming code, not here.

Bad values in this file can still alter control behavior indirectly. For example, an incorrect `DCHUBBUB_ARB_WATERMARK_CHANGE_REQUEST_MASK` could make watermark update flow poll or clear the wrong bit, and an incorrect `HUBPREQ0_DCSURF_FLIP_CONTROL__SURFACE_UPDATE_LOCK_MASK` could corrupt surface flip sequencing.

## State And Data Effects

- The chunk itself is immutable compile-time data.
- Consumers use these constants to extract or program hardware register fields for display memory requests, writeback, audio, virtual memory, p-state/self-refresh policy, MALL/cache behavior, surface flips, and performance/debug counters.
- Many visible fields are stateful hardware command/status bits: interrupt enables/clears/statuses, soft-reset bits, power-status bits, timeout and underflow status/clear bits, VM fault clear/status fields, surface flip pending/occurred/status bits, MALL in-use/outstanding bits, and buffer active/overflow/lock bits.
- Several fields model split 64-bit or larger addresses through low/high register pairs, such as MCIF writeback Y/C addresses, DCN VM page-table base/start/end addresses, surface in-use addresses, and HUBPREQ primary/secondary surface addresses.
- Repeated blocks encode instance-like state. Examples include MCIF writeback buffers 1-4, VTG controls 0-3, VM contexts 0-15, Azalia streams 0-15, endpoints 0-7, input endpoints 0-7, and HUBP/HUBPREQ instance 0.

## Dependencies

- The companion register offset header for this ASIC is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk supplies bit positions and masks but not MMIO offsets.
- Consumers are AMDGPU display/DC code under `sources/linux/drivers/gpu/drm/amd/display/`, especially register-table definitions and helpers for mmhubbub, writeback, hubbub, hubp/hubpreq, VM, power management, audio/Azalia, and debug/performance code.
- Field-access helper macros in the display driver depend on the naming contract. Macros such as `SF(...)`, `REG_GET`, `REG_SET`, and `REG_UPDATE` expect exact token names and exact `__SHIFT`/`_MASK` suffixes.
- Hardware semantics are external to the header. The file exposes bitfield layout but does not explain legal values, reset values, access type, write-one-to-clear behavior, ordering requirements, or clock/power preconditions.
- The layout appears generated from an ASIC register database; manual edits would be risky unless reconciled against the generator source.

## Risks And Invariants

- Exact macro spelling is an ABI for token-pasting register code. Renaming a register, field, or suffix can break compilation even when the numeric value is unchanged.
- Shift/mask pairs must remain consistent. A mask should cover the bit range implied by its shift and field width; inconsistent pairs can silently corrupt adjacent hardware fields.
- Chunk-local pair checks need boundary awareness. `MCIF_WB_BUF_1_STATUS` is partial at the start of this slice, and `HUBPREQ0_DCN_CUR1_TTU_CNTL0` is partial at the end.
- Generated register families are highly repetitive. Copy/paste or generation errors can compile cleanly while affecting only one instance, such as one Azalia stream, VM context, MCIF buffer, or HUBP0/HUBPREQ0 field.
- Several fields are status/clear or interrupt-related. Using a wrong mask on `*_CLEAR`, `*_ACK`, `*_STATUS`, or `*_INT_*` fields can lose hardware events or leave interrupts stuck.
- VM, security, TMZ, and aperture fields are sensitive. Incorrect masks in `DCN_VM_*`, `DCHUBBUB_SDPIF_PIPE_*_SEC_LVL`, `MCIF_WB_SECURITY_LEVEL`, or `HUBPREQ0_DCSURF_SURFACE_CONTROL` can route memory requests with the wrong translation/security attributes.
- Power and clock fields affect hardware liveness. Incorrect masks in `MMHUBBUB_MEM_PWR_*`, `DCHUBBUB_MEM_PWR_*`, `HUBP0_HUBP_CLK_CNTL`, `DCFCLK_CNTL`, and Azalia power/clock controls can cause hangs or unreliable status reads.
- Address split fields must align with consumers' address packing. Many high fields use only 4, 8, 16, or 30 bits, while low fields are often `0xFFFFFFFFL`; consumers must not assume uniform 64-bit masks.
- Some naming quirks appear generated and should not be "corrected" casually, such as `SURFACE_INUSE_RAED_NO_LATCH` and `DCHUBBUB_ARB_DISABL_EXIT_DEEPSLEEP_WHEN_PREFETCH_START_PENDING`.

## Unresolved Cross-Chunk References

- Lines before 4889 contain the opening of the file, include guard, earlier register families, and the missing beginning of `MCIF_WB_BUF_1_STATUS`.
- Lines after 7560 contain the rest of `HUBPREQ0_DCN_CUR1_TTU_CNTL0`, subsequent HUBPREQ0 fields such as DMDATA VM, aperture/TLB, prefetch/blank/flip parameter fields, later block instances, and the closing include guard.
- The matching offset values and base-index information are outside this chunk in `dcn_4_1_0_offset.h`.
- The actual call sites that program these fields are outside this header; this chunk alone cannot determine legal programming order, reset sequencing, polling loops, or access permissions.
- The hardware register database or generation scripts are not visible here, so this report cannot validate whether removed/added fields relative to earlier DCN generations are intentional ASIC differences.


### chunk_fbe957f1121d_0004 lines 7561-10075

# Chunk Research: chunk_fbe957f1121d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 7561-10075

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask header for AMD display hardware registers. It is entirely preprocessor data: each register field has a `__SHIFT` macro and a matching `__MASK` macro used by register update helpers and generated register tables.

The range begins in the middle of the `HUBPREQ0_DCN_CUR1_TTU_CNTL0` register field list and continues through the rest of visible `HUBPREQ0` request/timing/status fields. It then covers complete `HUBPRET0`, `CURSOR0_0`, `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, `HUBP2`, `HUBPREQ2`, `HUBPRET2`, and `CURSOR0_2` field groups, plus the beginning of `HUBP3`. The range ends in the middle of `HUBP3_DCHUBP_CNTL`, after `HUBP_TIMEOUT_STATUS_MASK`.

## APIs And Data Defined

The public API surface is a set of C preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, inline helpers, or include-guard directives in this slice.

Major visible register families include:

- `HUBPREQ0` continuation: request timing, VM/display metadata status, VM system aperture and L1 TLB controls, blank/prefetch/vblank/flip/nominal DLG parameters, per-line delivery timing, cursor timing adjustment, memory power controls/status, UCLK p-state forcing, and request-status registers.
- `HUBPRET0`, `HUBPRET1`, and `HUBPRET2`: return/readout-side control, read-line windows, vblank/read-line interrupt masks/types/clear/status bits, memory power control/status, and read-line snapshot/status fields.
- `CURSOR0_0`, `CURSOR0_1`, and `CURSOR0_2`: cursor enable/mode/address/size/position/hotspot/stereo/destination-offset fields, cursor memory power state, display metadata address/control/QoS/status/SW data fields, and HUBP 3D LUT control/address/DLG fields.
- `HUBP1` and `HUBP2`: surface format/tiling/viewport fields, request-size configuration, main HUBP control/status bits, clock gating/status bits, VM page and MALL configuration/status, MCACHE ID configuration, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ1` and `HUBPREQ2`: surface pitch, VMID, primary/secondary luma and chroma surface addresses, surface DCC/TMZ control, flip control/interrupt/status, in-use and earliest-in-use address snapshots, TTU/QoS controls, VM controls, DLG timing parameters, memory power controls/status, p-state forcing, and status registers.
- `HUBP3` beginning: surface format/tiling/viewport fields, request-size configuration, and the first part of `DCHUBP_CNTL`.

The repeated instance prefixes are semantically important. For example, `HUBPREQ1_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE_MASK` and `HUBPREQ2_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE_MASK` have the same bit layout but target different generated register names and different display pipe instances when paired with offset definitions.

## Control Flow

There is no runtime control flow in this chunk. The macros influence driver behavior indirectly through compile-time token pasting and field-update helpers.

Typical consumer flow:

1. DCN 4.1.0 display code includes this header together with the matching offset header.
2. Register-table macros select a register name and paste field names into the generated `__SHIFT` and `_MASK` constants.
3. Helper code composes field values by shifting input values by `__SHIFT`, applying `_MASK`, and writing or updating MMIO registers.
4. Hardware then uses those programmed fields to control HUBP surface fetch, HUBPREQ request generation, HUBPRET read-line/interrupt behavior, cursor fetch, DLG timing, VM translation behavior, MALL behavior, power gating, and status reporting.

Because the file is generated, the visible ordering is not executable control flow, but the ordering mirrors hardware address blocks and repeated pipe instances. That regularity is likely relied on by maintainers and regeneration checks.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants define how consumers read or write bitfields inside MMIO registers.

Hardware state affected by consumers includes:

- Surface fetch state: pixel format, rotation, mirror, alpha-plane enable, tiling mode, swath/chunk/PTE group sizing, luma/chroma viewport start and dimensions, and primary/secondary surface address tracking.
- Request/timing state: TTU request delivery cycles, QoS fixed levels and ramp disable bits, vblank/flip/nominal PTE/meta timing, prefetch ratios, per-line delivery timing, destination timing, and p-state-force controls.
- VM and memory state: VMID selection, system aperture bounds, L1 TLB enable/system-access behavior, DMDATA VM fault/underflow/late/done status, DCC/TMZ surface controls, DPTE/TPTE/PDE memory power force/disable/status, cursor memory power, and HUBPRET memory power.
- Interrupt and status state: surface flip interrupt masks/types/clears/status, HUBPRET vblank/read-line interrupt controls, HUBPREQ status registers for self-refresh, p-state allowance, QoS urgent, vblank, recovery/flush, flip active, and 3D LUT status.
- Cursor and metadata state: cursor surface address, size, position, hotspot, stereo offsets, destination offset, DMDATA address/control/QoS/status/SW data, and 3D LUT address/control/DLG timing.
- MALL and clock state: MALL request/retrieve/prefetch status, sub-viewport MALL fields, MCACHE IDs, clock gate disable/on status bits, and DCFCLK/DPPCLK measurement windows.

## Dependencies

- The matching offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` are required to turn these field masks into complete register access tables.
- AMD display register helper macros and functions consume these names through token pasting and field update logic. Common patterns in this driver family include generated register lists, `REG_SET`, `REG_UPDATE`, `REG_GET`, and related MMIO helpers.
- DCN HUBP/HUBPREQ/HUBPRET/cursor implementation code depends on the field names staying exactly aligned with the generated register tables for each instance.
- The numeric field meanings depend on the ASIC register specification or generator database. This chunk supplies bit positions and masks, not value enumerations.
- Neighbor chunks are required for complete register groups at both edges of this range.

## Risks And Invariants

- Exact generated values are the core invariant. A changed shift or mask can silently program the wrong bits inside a hardware register.
- Name spelling is part of the API. Token-pasting consumers will fail to compile, or worse select a different field, if prefixes such as `HUBPREQ1`, `HUBPREQ2`, `CURSOR0_1`, or suffixes such as `_C`, `_HIGH`, `_STATUS_CLEAR`, and `_INT_STATUS` are changed.
- Repeated instances must remain structurally aligned. `HUBP1`, `HUBP2`, and the start of `HUBP3` use the same register shapes; accidental copy/paste drift between instances would be hard to detect from C type checking alone.
- Mask width must match shift and hardware field width. Many fields are packed tightly, such as 1-bit status flags, 2-bit power states, 4-bit QoS/VMID fields, 14- to 23-bit timing counters, and 32-bit low address fields.
- Status-clear fields are risky because consumers may write one to clear latched hardware state. Confusing status bits with clear bits can lose diagnostic state or leave interrupts asserted.
- Address high/low pairs and `_C` chroma variants are split across separate macros. Consumers need the correct pair for 64-bit addresses and luma/chroma planes.
- Some macros in this requested range are partial groups due to chunk boundaries. Automated validation must not treat the missing earlier/later fields as absent from the full source file.
- These are hardware-facing macros; changing them should generally happen only through the register generator or an audited sync with the authoritative ASIC register database.

## Unresolved Cross-Chunk References

- Lines before 7561 contain the start of `HUBPREQ0_DCN_CUR1_TTU_CNTL0`, including `REFCYC_PER_REQ_DELIVERY__SHIFT`; this chunk only contains the later shifts and all masks for that register.
- Lines before 7561 also contain earlier `HUBPREQ0` surface address, surface control, flip, TTU, and QoS definitions needed to understand the full `HUBPREQ0` block.
- Lines after 10075 contain the remaining masks for `HUBP3_DCHUBP_CNTL`, including timeout threshold/status clear/interrupt enable and underflow status/clear masks.
- Lines after 10075 also contain the rest of `HUBP3`, likely mirroring the complete `HUBP1` and `HUBP2` groups visible in this chunk, plus later `HUBPREQ3`, `HUBPRET3`, cursor, and subsequent display blocks.
- The offset header and consuming DCN 4.1.0 C files are outside this chunk, so absolute MMIO addresses and actual programming sequences cannot be verified here.
- The generated-source database is outside this chunk; field value enumerations and hardware reset/default behavior are not visible from masks and shifts alone.


### chunk_f54a18994864_0005 lines 10076-12613

# Chunk Research: chunk_f54a18994864_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 10076-12613

## Scope

This chunk is a middle slice of the generated AMD DCN 4.1.0 shift/mask register-field header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts in the middle of the `HUBP3_DCHUBP_CNTL` field list, with only the final mask definitions visible for that register. It then covers the end of the HUBP3 field definitions, the full visible `HUBPREQ3`, `HUBPRET3`, and `CURSOR0_3` address blocks, and a large part of DPP0 field definitions (`CNVC_CFG0`, `CM_CUR0`, `DSCL0`, `CM0`, `DPP_TOP0`). It ends inside the DPP1 `CNVC_CFG1_PRE_REALPHA` register group after the first shift macro; the remaining shift/mask macros for that register are in the next chunk.

The visible range contains 2,110 `#define` lines: 1,053 `__SHIFT` constants, 1,057 `_MASK` constants, and field definitions for about 396 register names. The shift/mask count mismatch is caused by chunk boundaries cutting register groups.

## APIs And Data Defined

- The public API surface is a generated macro namespace shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift constants hold the bit position of a field within a 32-bit MMIO register, for example `HUBP3_HUBP_CLK_CNTL__HUBP_CLOCK_ENABLE__SHIFT 0x0`.
- Mask constants hold the field mask in register position, for example `HUBP3_HUBP_CLK_CNTL__HUBP_TEST_CLK_SEL_MASK 0xF0000000L`.
- These macros are paired with the matching DCN 4.1.0 offset header. The offset header identifies a register address; this header identifies the bitfields within that register.

Major visible register families:

- HUBP3 tail fields: hubp clock gating/status, virtual memory page config, MALL/cache controls, SUBVP/MALL status, DCFCLK/DPPCLK measurement windows, and the tail masks for `HUBP3_DCHUBP_CNTL`.
- `HUBPREQ3`: surface pitch, VMID, primary/secondary luma/chroma surface addresses, DCC/TMZ surface control, flip control/interrupt/status, in-use/earliest-in-use addresses, expansion modes, TTU/QoS, VM/TLB aperture, blanking/destination/prefetch timing, vblank/flip/nominal delivery parameters, cursor request timing, request memory power, UCLK p-state force, and multiword status registers.
- `HUBPRET3`: return/read-line control, memory power control/status, read-line counters/status, and interrupt status/clear/mask fields.
- `CURSOR0_3`: cursor enable/control, surface address, size/position/hot spot, stereo controls, cursor memory power, DMDATA address/control/QoS/status/software access, and HUBP 3DLUT address/control/DLG parameters.
- DPP0 converter/color/scaler/top blocks: `CNVC_CFG0` format conversion, keying, alpha, pre-CSC matrices, degamma/realpha; `CM_CUR0` cursor color/matrix controls; `DSCL0` scaler coefficient RAM, mode/tap/init, line-buffer, autocal, EASF/sharpness/filter parameters, and scaler memory power; `CM0` post-CSC, gamma correction LUT/RAM A and B regions, HDR multiplier, memory power, dealpha, coefficient format, and debug index/data; `DPP_TOP0` control, soft reset, CRC value/control, and host-read control.
- Beginning of DPP1 converter block: `CNVC_CFG1` mirrors the visible `CNVC_CFG0` converter fields through the first `CNVC_CFG1_PRE_REALPHA` shift macro.

## Control Flow

There is no runtime control flow in this chunk. The control-flow relevance is indirect:

1. A DCN 4.1.0 implementation file includes `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Register-table macros paste a register token and field token into the generated `__SHIFT` and `_MASK` names.
3. Field update helpers combine an MMIO register offset with the field mask and shift to read, update, or write specific hardware bits.
4. Higher-level display code uses those helpers while enabling planes, programming surfaces, changing flips, configuring VM requests, programming cursor state, setting scaler/filter/color state, collecting CRCs, or handling power/status fields.

Thus, this chunk does not branch by itself, but its constants steer later MMIO field updates. A wrong shift or mask changes which hardware bits are tested or modified by display control paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used by consumers to interpret and modify DCN hardware registers.
- State affected by consumers includes HUBP3 request/clock/MALL status, HUBPREQ3 surface addresses and flip state, VM/TLB request behavior, memory power state, cursor and DMDATA state, scaler coefficients and sharpening/filter state, color-conversion matrices, gamma-correction RAM region programming, DPP soft reset/CRC state, and converter alpha/keying controls.
- Several fields are status or clear-style bits, such as flip interrupt clear/status, VM fault/underflow clear, HUBPRET interrupt clear, MALL status, DPP CRC pending/state, and memory power status fields. Consumers must distinguish write-one-to-clear/status semantics from normal configuration fields; this header supplies bit positions only, not access semantics.
- Repeated instance naming is part of the state contract. For example, `CNVC_CFG0` and `CNVC_CFG1` have parallel field names for different DPP instances, while `HUBPREQ3`/`HUBPRET3`/`CURSOR0_3` are tied to the HUBP3 pipeline.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/*.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` include the DCN 4.1.0 generated offset and shift/mask headers.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; it supplies `mm...` register offsets and base indexes for the register names whose fields are defined here.
- Display register-list macros in shared DC code depend on exact token names. Patterns such as `TF_SF(<REGISTER>, <FIELD>, mask_sh)` and related register-field macros expand through these generated shift/mask definitions.
- The hardware semantics come from the DCN 4.1.0 register specification or generator inputs, not from this header. This chunk exposes bit layout, but not value enumerations, reset values, side effects, or ordering requirements.
- Neighbor ASIC headers for other DCN versions have similar field namespaces, but the DCN 4.1.0 header is the authoritative contract for dcn401 consumers.

## Risks And Invariants

- Exact generated-map fidelity is the primary invariant. Changing a hex mask, shift value, register prefix, or field suffix can compile cleanly while causing wrong MMIO bits to be read or written.
- Shift/mask pairs must remain paired by field name. This chunk starts after the `HUBP3_DCHUBP_CNTL` shift definitions and ends before the rest of `CNVC_CFG1_PRE_REALPHA`, so local pair-count checks must account for cross-chunk continuation.
- Token spelling is an API. The double-underscore convention and suffixes `__SHIFT` and `_MASK` are consumed by macro token pasting; cosmetic renames are source-breaking.
- Instance numbers are significant. Copying `CNVC_CFG0` fields into `CNVC_CFG1`, or `DSCL0`/`CM0` fields into another DPP instance without changing prefixes consistently, would target the wrong pipeline.
- Many fields are multi-bit packed values, such as QoS levels, region LUT offsets, matrix coefficients, scale ratios, and address-high/VMID fields. Mask width must match hardware encoding; off-by-one masks can corrupt adjacent fields.
- Some fields represent status/clear/interrupt behavior. A consumer that writes a field using only mask/shift information without respecting hardware access semantics can clear sticky state or fail to acknowledge interrupts.
- The header is generated-style data. Manual edits are high risk unless validated against the source register database and matching offset header.

## Unresolved Cross-Chunk References

- Lines before 10076 contain the beginning of `HUBP3_DCHUBP_CNTL`, including its field shift definitions and earlier masks.
- Lines after 12613 contain the rest of `CNVC_CFG1_PRE_REALPHA` and the following DPP1 color/scaler/top register-field definitions.
- The matching `dcn_4_1_0_offset.h` register offsets and base indexes are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The consuming register-table definitions and read/write helper implementations are outside this range, primarily in shared AMD display DC code and dcn401-specific resource/clock/IRQ/GPIO/DMUB files.
- Field value enumerations, reset values, write-one-to-clear behavior, latch timing, and programming order constraints are not visible in this generated shift/mask slice.


### chunk_237fe35152f6_0006 lines 12614-15152

# Chunk Research: chunk_237fe35152f6_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Line range: 12614-15152

## Scope And Purpose

This chunk is a generated DCN 4.1.0 ASIC register bitfield header slice. It exports C preprocessor constants, not functions or executable control flow. Each register field is represented by a `__SHIFT` constant and a matching `_MASK` constant, forming the bitfield contract used by AMDGPU display code to compose and decode memory-mapped register values.

The visible range starts at the tail of `CNVC_CFG1_PRE_REALPHA`, then covers display pipe 1 cursor/color/scaler/color-management/top controls, starts display pipe 2 converter/cursor/scaler/color-management controls, and ends mid-register at `CM2_CM_GAMCOR_RAMA_REGION_18_19`.

## API Surface

The chunk's public API is the macro namespace emitted by the register generator. Important exported families are:

- `CNVC_CFG1_PRE_REALPHA__*` at lines 12614-12616. This is only the tail of the previous converter block, exposing pre-realpha enable and alpha-blend enable masks/shifts for pipe 1.
- `CM_CUR1_*` at lines 12619-12717. These define pipe 1 cursor control, cursor palette colors, floating-point scale/bias, cursor matrix mode/current state/format, and two banks of cursor matrix coefficients.
- `DSCL1_*` at lines 12720-13353. These define pipe 1 display scaler controls: coefficient RAM selection/data, scaler mode, tap counts, 2-tap hardcoded/sharpness controls, manual replication, horizontal/vertical luma and chroma ratios and initial phases, black color, update/autocal, overscan, OTG blank windows, RECOUT/MPC sizes, line-buffer data/memory controls, memory power/status controls, output buffer controls, EASF controls, sharpen controls, and sharpen delta LUT memory controls.
- `CM1_*` at lines 13356-13922. These define pipe 1 color-management controls: CM enable, post-CSC control, post-CSC coefficient banks A/B, output bias fields, gamma correction control/LUT index/data/control, gamma RAM A and RAM B start/end/offset/region fields, HDR multiplier, memory power/status, dealpha, and coefficient format.
- `DPP_TOP1_*` at lines 13924-13989. These define pipe 1 DPP top-level control, soft reset, CRC value/control, and host read control.
- `CNVC_CFG2_*` at lines 13992-14157. These start display pipe 2 converter format and pre-processing field definitions, including surface pixel format, format control, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix banks, coefficient format, pre-degamma, and pre-realpha.
- `CM_CUR2_*` at lines 14160-14258. These mirror the pipe 1 cursor macros for display pipe 2.
- `DSCL2_*` at lines 14261-14894. These mirror the pipe 1 scaler, EASF, sharpen, and scaler-memory macros for display pipe 2.
- `CM2_*` at lines 14897-15152. These start the pipe 2 color-management block, including CM control, post-CSC coefficients, biases, gamma correction control/LUT access, and the beginning of gamma RAM A region programming. The block is incomplete at the chunk end.

These macros are designed to be consumed with the matching offset header, `dcn_4_1_0_offset.h`, where `reg...` symbols provide register addresses and base-index values. The shift/mask symbols alone do not identify register addresses.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows hardware address-block order:

1. Finish `CNVC_CFG1_PRE_REALPHA`.
2. Define DPP1 cursor bitfields in `dcn_dcec_dpp1_dispdec_cm_cur_dispdec`.
3. Define DPP1 scaler and image-sharpening bitfields in `dcn_dcec_dpp1_dispdec_dscl_dispdec`.
4. Define DPP1 color-management bitfields in `dcn_dcec_dpp1_dispdec_cm_dispdec`.
5. Define DPP1 top-level control/CRC fields.
6. Begin DPP2 converter, cursor, scaler, and color-management bitfields.

Runtime sequencing is imposed by consumers such as `REG_SET`, `REG_UPDATE`, and `REG_GET` call sites in the display driver. For example, scaler coefficient programming uses `SCL_COEF_RAM_TAP_SELECT` and `SCL_COEF_RAM_TAP_DATA`; gamma programming switches/selects LUT RAM via `CM_GAMCOR_CONTROL`, addresses `CM_GAMCOR_LUT_INDEX`, writes `CM_GAMCOR_LUT_DATA`, and configures RAM region metadata. This header provides only the bit positions that make those operations possible.

## State Model

The chunk encodes hardware register state layout:

- Cursor state includes enable, mode, pixel inversion, ROM cursor enable, alpha modulation, update-pending status, palette colors, FP scale/bias, matrix mode/current state, coefficient format, and banked matrix coefficients.
- Scaler state includes coefficient RAM bank/phase/filter selection, tap counts, luma/chroma scale ratios and initial phases, boundary/replication behavior, RECOUT/MPC geometry, line-buffer format/depth/power state, scaler memory power gates, output buffer power, EASF mode and coefficients, and image-sharpen controls.
- Color-management state includes CM enable, post-CSC mode and banked coefficients, biases, gamma correction active/current mode and selected RAM, LUT host/read/write controls, gamma region descriptors, HDR multiplier, memory power controls/status, and dealpha/coefficient-format controls.
- Top-level DPP state includes DPP disable/clock enable, soft reset, CRC capture values and mode, and host read control.

Several fields expose double-buffering or current-state readback semantics: `CUR0_MATRIX_MODE_CURRENT`, `SCL_COEF_RAM_SELECT_CURRENT`, `CM_GAMCOR_MODE_CURRENT`, `CM_GAMCOR_SELECT_CURRENT`, and LUT/RAM A/B naming indicate hardware-managed active versus staged configuration. Misusing write-side fields without observing current/readback fields can create frame-boundary or bank-selection hazards.

## Dependencies And Consumers

This header is included by DCN401 modules such as:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.h`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.h`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_dscl.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_cm.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`

The key integration pattern is that resource and DPP headers build register tables with macros such as `SRI_ARR(...)` for addresses and `TF_SF(...)` for masks/shifts. Those tables normalize per-instance register names like `DSCL1_SCL_MODE` or `CM2_CM_GAMCOR_CONTROL` into generic logical fields used by DCN DPP code. Runtime code then uses `REG_SET`, `REG_SET_N`, `REG_UPDATE`, and `REG_GET` helpers against those tables.

This chunk also depends structurally on generated naming consistency across register instances. Pipe 1 and pipe 2 blocks are expected to mirror pipe 0 declarations visible in earlier chunks because DCN401 table macros often instantiate fields from `...0...` names and expand them by instance id. Any mismatch in this header can break table generation or cause incorrect per-pipe register access.

## Risks

- Bitfield constants are hardware ABI. An incorrect mask or shift silently writes the wrong bits in MMIO registers, which can produce display corruption, hangs, failed power gating, or incorrect color/scaler output.
- Several masks use the upper half or high bit of a 32-bit register, such as `0xFFFF0000L`, `0x80000000L`, and `0x70000000L`. Consumers must keep these values in unsigned 32-bit arithmetic paths; signed interpretation or truncation would be risky.
- The generated `L` suffix is part of the existing style. Portability depends on consumer macros casting appropriately when `long` width differs between compilation targets.
- Register families are duplicated across pipe instances. Copy/paste or generator alignment errors are hard to detect by compilation because all symbols are valid macros; behavioral validation needs hardware register documentation or cross-generation comparison.
- Memory power controls such as `DSCL*_DSCL_MEM_PWR_CTRL`, `DSCL*_ISHARP_DELTA_LUT_MEM_PWR_CTRL`, and `CM*_CM_MEM_PWR_CTRL` are especially sensitive. Incorrect force/disable sequencing can make later LUT or scaler writes ineffective.
- Gamma LUT programming is banked and stateful. `CM*_CM_GAMCOR_SELECT`, `*_CURRENT`, `LUT_INDEX`, `LUT_DATA`, and RAMA/RAMB region fields must agree with driver-side RAM selection logic.
- This chunk cuts off during the `CM2_CM_GAMCOR_RAMA_REGION_18_19` register, so a report or merge that treats this chunk as a complete CM2 block would miss later RAMA/RAMB and trailing CM2 fields.

## Unresolved Cross-Chunk References

- The first three lines are the tail of `CNVC_CFG1_PRE_REALPHA`; the register comment and `PRE_REALPHA_EN__SHIFT` are in the previous chunk.
- The matching pipe 0 definitions are outside this line range. They are needed to understand how DCN401 generic DPP table macros instantiate arrays and how per-pipe macros are expected to mirror each other.
- The full `CM2_CM_GAMCOR_RAMA_REGION_18_19` register and the remainder of the `CM2` color-management block continue in the next chunk.
- Address definitions in `dcn_4_1_0_offset.h` are outside this chunk and are required to map these bitfields to MMIO addresses.
- Enum value meanings for fields such as `DSCL_MODE`, `SCL_COEF_RAM_FILTER_TYPE`, `CM_GAMCOR_MODE`, `CUR0_MATRIX_MODE`, EASF modes, and ISHARP modes are not defined here. They are likely in shared SOC/DCN enum headers or display driver constants.
- Runtime sequencing and locking for register writes are defined in consumers under `drivers/gpu/drm/amd/display/dc/dpp/dcn401/` and shared DCN DPP code, not in this generated header.


### chunk_36b33e7a3d10_0007 lines 15153-17713

# Chunk Research: chunk_36b33e7a3d10_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 15153-17713

## Scope

This chunk is part of a generated AMD DCN 4.1.0 register shift/mask header. It contains 2,111 preprocessor constants and no functions, structs, enums, storage definitions, or executable statements. The exported surface is the set of `#define` macros naming register bit-field shifts and masks for DPP2/DPP3 color/scaler/top blocks, MPC MPCC blocks, MPC global configuration/status, and the beginning of MPCC OGAM0.

The chunk starts in the middle of the `CM2_CM_GAMCOR_RAMA_REGION_*` gamma-correction region table and ends in the middle of `MPCC_OGAM0_MPCC_OGAM_RAMA_*` definitions. Both boundaries require adjacent chunks for complete register-family coverage.

## APIs and Register Macro Surface

The public API is macro-only. Each register field appears as one or both of:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Driver code normally combines these with register address macros from the matching `dcn_4_1_0_offset.h` file and AMD register helpers/macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated register lists elsewhere in the DCN driver. This header itself only supplies bit positions and masks.

Major macro families visible in this chunk:

- `CM2_CM_GAMCOR_*`: the tail of DPP2 color-management gamma correction. Visible fields finish RAM A region pairs 18-33, define full RAM B start/end/slope/base/offset controls, RAM B region pairs 0-33, HDR multiplier coefficient, CM memory power control/status, dealpha, and coefficient format fields.
- `DPP_TOP2_*`: DPP2 top-level control, reset, CRC values/control, and host-read control.
- `CNVC_CFG3_*`: DPP3 converter configuration, including surface pixel format, format control, floating-point conversion bias/scale, color-keyer controls and color channels, alpha 2-bit LUT, pre-dealpha, pre-CSC matrix A/B coefficients, pre-degamma, and pre-realpha.
- `CM_CUR3_*`: DPP3 cursor color-management controls, cursor color registers, FP scale/bias, matrix mode, and A/B cursor matrix coefficient banks.
- `DSCL3_*`: DPP3 display scaler setup. This is the largest single family in the chunk and covers coefficient RAM addressing/data, scaler mode/taps/ratios/init values, chroma and luma paths, overscan, OTG blanking, recout/MPC dimensions, line-buffer data and memory controls, DSCL/OBUF memory power state, EASF sharpening/ring estimation/bilateral filter controls, and ISHARP mode/delta/noise/PWL controls.
- `CM3_CM_*`: DPP3 color-management post-CSC, bias, gamma-correction LUT access/control, RAM A and RAM B gamma region programming, HDR multiplier, CM memory power, dealpha, and coefficient format fields.
- `DPP_TOP3_*`: DPP3 top-level control, soft reset, CRC values/control, and host-read control.
- `MPCC0_*` through `MPCC3_*`: four repeated MPC blending/compositor channel blocks, each with top/bottom input select, OPP id, MPCC blend control, stereo/multiplex control, update-lock select/status, top and bottom gains, movable CM location, background color, OGAM memory power control, and idle/busy/disabled status.
- `MPC_*` and lock/HUBP/DWB fields: MPC clock/reset, CRC, bypass background color, host read, DPP pending status, miscellaneous pending status, four sets of update-lock bits, HUBP0-3 3DLUT FL config and bias/scale, and DWB0 mux/status.
- `MPCC_OGAM0_*`: the beginning of MPCC output-gamma block 0: OGAM mode/select/current state, LUT index/data/control, and RAM A start controls plus the beginning of start-slope/start-base controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish DPP2 CM gamma correction definitions from the previous chunk.
2. Emit DPP2 top-level register field definitions.
3. Enter DPP3 address blocks in display-pipe order: converter, cursor CM, scaler, color management, DPP top.
4. Enter MPC address blocks in compositor order: MPCC0, MPCC1, MPCC2, MPCC3, then shared MPC configuration/status.
5. Start MPCC OGAM0 definitions, which continue beyond this chunk.

The generated order matters mainly for human diffing and for consistency with companion offset/address headers. C preprocessing does not impose behavior from declaration order unless consumers rely on `#ifdef` visibility after inclusion, which is not apparent in this slice.

## State and Data Semantics

This header has no C storage state, but the macros describe hardware state fields:

- Shift values are bit offsets within 32-bit MMIO registers, commonly `0x0`, `0x4`, `0x8`, `0xc`, `0x10`, `0x14`, `0x18`, `0x1c`, or `0x1f`.
- Mask values describe the writable/readable field width. Many are packed two-field registers, such as low 16-bit coefficient fields plus high 16-bit coefficient fields (`0x0000FFFFL` and `0xFFFF0000L`), 14-bit coordinate/size fields (`0x00003FFFL` and `0x3FFF0000L`), 18-bit gamma-base/slope fields (`0x0003FFFFL`), or 9-bit LUT offsets (`0x000001FFL`, `0x01FF0000L`).
- Gamma correction RAM A/RAM B region macros encode pairs of regions per register. For each pair, the first region uses low bits for LUT offset and number of segments, and the second region uses the upper half of the word with segment count at bits 28-30.
- LUT access fields such as `*_LUT_INDEX`, `*_LUT_DATA`, and `*_LUT_CONTROL` represent indexed hardware table programming state. The masks imply 9-bit indices and 18-bit data for gamma/OGAM LUTs in this slice.
- Pending, current, status, and update-lock fields represent latched hardware state, for example `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `MPC_DPP_PENDING_STATUS__IN_DPP*_...`, and `MPCC*_MPCC_STATUS__MPCC_IDLE/BUSY/DISABLED`.
- Memory power fields encode force/disable/mode/state bits for CM, DSCL, OBUF, MPCC OGAM, and ISHARP delta LUT memories. These are hardware power-management controls/status values, not software-owned variables.

## Dependencies and Integration Points

This chunk depends on the rest of the generated ASIC register set:

- Companion offset/address macros in the same generated DCN 4.1.0 register family identify the MMIO register addresses; this file only defines field layout.
- Register-access helper code in the AMDGPU DC driver consumes these macros to construct read-modify-write operations. The field naming convention is the dependency contract.
- Adjacent chunks in this same header define earlier DPP2 CM fields and later MPCC OGAM0 fields, plus additional blocks not visible here.
- The hardware documentation or generator input is the real source of truth for bit positions; this file is generated output and has no local validation logic.
- Consumers must include this header in a context where macro names do not collide with other ASIC generations. The long prefixes (`CM3_`, `DSCL3_`, `MPCC0_`, etc.) are the namespacing mechanism.

## Risks and Edge Cases

- Boundary incompleteness: line 15153 starts after the `CM2_CM_GAMCOR_RAMA_REGION_18_19` comment and after earlier RAM A region definitions. Line 17713 ends before the rest of `MPCC_OGAM0_MPCC_OGAM_RAMA_START_BASE_CNTL_*`, end controls, offsets, and region pairs. A per-file report must merge neighboring chunks for complete families.
- Generated-header drift: these macros must match companion register address headers and the ASIC specification. A single wrong shift or mask can cause silent MMIO corruption because there is no type checking around raw macro use.
- Repeated block copy risk: `MPCC0`-`MPCC3` definitions are near-identical. Generator or manual patch mistakes could affect only one instance while review assumes symmetry.
- Packed-field width risk: many registers pack signed/fixed-point or coefficient fields into 16-bit, 18-bit, 19-bit, 27-bit, or 32-bit masks. Callers must clamp and encode values correctly before shifting; the masks do not document signedness, scale, or valid enumerants.
- Read-only versus writable ambiguity: status/current/pending fields are represented the same way as writable controls. The macro names reveal likely semantics, but the header does not enforce access direction.
- Cross-generation collision risk: similar block names exist in other `dcn_*_sh_mask.h` headers. Including the wrong ASIC generation would still compile in many call sites but program incompatible hardware fields.
- Literal suffix portability: masks use `L` suffixes. On Linux-supported builds this is normal, but consumers should still treat them as register-width constants and avoid assumptions about signed `long` arithmetic when composing high-bit masks such as `0xFFFF0000L` or `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- The chunk begins inside the DPP2 CM gamma RAM A region table. Earlier chunks define `CM2_CM_GAMCOR_RAMA_*` controls, LUT access, RAM A start/end/offset, and region pairs before 18-19.
- The `DPP_TOP2` address block is visible, but earlier DPP2 converter, cursor, scaler, and CM setup likely appear before this range.
- The MPCC OGAM0 block continues after line 17713. This chunk only reaches the first start-slope/start-base controls and does not cover OGAM0 RAM A end/offset/region definitions, RAM B, HDR/memory controls, or any OGAM1+ blocks if present.
- The register address macros, field enumerant meanings, valid value ranges, and write sequencing are outside this `_sh_mask.h` slice and must be resolved from companion headers, generated register lists, and DCN driver implementation files.


### chunk_5d080f9b58d1_0008 lines 17714-20202

# Chunk Research: chunk_5d080f9b58d1_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 17714-20202

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask header. It contains C preprocessor definitions for MMIO register bitfields in MPC MPCC output-gamma and MCM shaper blocks.

The range is declarative only. It has no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover the tail of `MPCC_OGAM0`, complete-looking `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` output-gamma bitfield groups, and the beginning of `MPCC_MCM0` MCM shaper bitfields. The chunk starts in the middle of the `MPCC_OGAM0_MPCC_OGAM_RAMA_*` block and ends in the middle of `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31`.

## APIs And Data Defined

- The exposed API is a set of `#define` constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Consumers use these constants with matching register-offset macros from `dcn_4_1_0_offset.h` and register update helpers that shift, mask, and merge bitfield values.
- The output-gamma blocks define:
  - `MPCC_OGAM*_MPCC_OGAM_CONTROL` fields for `MPCC_OGAM_MODE`, `MPCC_OGAM_SELECT`, `MPCC_OGAM_PWL_DISABLE`, and current-state mirror fields.
  - `MPCC_OGAM*_MPCC_OGAM_LUT_INDEX`, `MPCC_OGAM_LUT_DATA`, and `MPCC_OGAM_LUT_CONTROL` fields for indexed LUT access, color-channel write masks, read color selection, debug read, host selection, and config mode.
  - `MPCC_OGAM*_MPCC_OGAM_RAMA_*` and `RAMB_*` fields for B/G/R start, start segment, start slope, start base, end base, end, end slope, per-channel offsets, and region descriptors.
  - region descriptor registers from `REGION_0_1` through `REGION_32_33`, where each packed register carries two regions. Each region has `LUT_OFFSET` and `NUM_SEGMENTS` fields using repeated shifts `0x0`, `0xc`, `0x10`, and `0x1c` with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
  - gamut remap configuration through `MPCC_GAMUT_REMAP_COEF_FORMAT`, `MPCC_GAMUT_REMAP_MODE`, and packed coefficient pairs `MPC_GAMUT_REMAP_C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34` for matrix banks `A` and `B`.
- The MCM shaper block defines:
  - `MPCC_MCM0_MPCC_MCM_SHAPER_CONTROL` fields for LUT mode and current mode.
  - per-channel shaper offset fields for R/G/B, scale fields for R and packed G/B, LUT index/data fields, and a write-enable/write-select register.
  - `MPCC_MCM0_MPCC_MCM_SHAPER_RAMA_*` start, end, and region descriptor fields.
  - `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_*` start, end, and region descriptors through the first mask line of `RAMB_REGION_30_31`.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is through macro expansion:

1. DCN display code includes this generated shift/mask header along with the matching generated offset header.
2. Register table macros bind a logical register name to its offset, shift, and mask constants.
3. Read/modify/write helpers use `__SHIFT` and `_MASK` definitions to isolate or update one field without disturbing neighboring fields.
4. Hardware-visible behavior changes when consumers write MPCC output gamma LUTs, shaper LUTs, region descriptors, offsets/scales, or gamut remap controls.

The repeated register blocks imply a programming sequence, but that sequence is not implemented here: select/control the LUT path, set LUT index/control, write LUT data, configure RAM A/B regions and start/end parameters, then enable or select the desired gamma/remap mode.

## State And Data Effects

- This header has no local mutable state and performs no reads or writes.
- The constants describe hardware register state owned by the DCN MPC/MPCC display pipeline.
- Output-gamma state represented here includes LUT memory addressing, active/configuration RAM bank selection, B/G/R piecewise-linear region metadata, offsets, start/end bases and slopes, current mode/select mirrors, and optional gamut remap matrix coefficients.
- MCM shaper state represented here includes shaper LUT mode/current mode, RGB offsets and scales, LUT index/data write selection, and RAM A/B region layout.
- Several fields are packed into one 32-bit register. For example, two region descriptors share one register, and gamut remap coefficient pairs use lower and upper 16-bit halves. Consumers must preserve unrelated fields during updates.

## Dependencies

- The matching offset definitions for these register names should be in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`.
- Register access depends on AMD display core helper macros and functions that consume generated `__SHIFT` and `_MASK` names, commonly through token pasting in register tables and read/modify/write wrappers.
- The semantic owner is the AMD DCN MPC/MPCC code that programs output gamma, MCM shaper, LUT, and gamut remap hardware. This chunk only supplies field positions and masks.
- The repeated `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` blocks depend on identical field layouts across MPCC OGAM instances. Instance-specific offsets are external.
- Correct use also depends on the hardware programming model for double-buffered RAM A/RAM B LUT configuration and current-state fields, which is outside this generated header.

## Risks And Invariants

- Numeric values are hardware ABI. A wrong shift or mask can silently update the wrong bits in an MMIO register.
- Macro names are part of the API. Token-pasting consumers require exact register and field spellings, including instance numbers, channel suffixes, and `_SHIFT`/`_MASK` suffixes.
- Packed-field invariants must hold: region descriptors consistently use lower LUT offset bits, lower segment-count bits, upper LUT offset bits, and upper segment-count bits; coefficient pairs consistently use `0x0000FFFFL` and `0xFFFF0000L`.
- The visible `MPCC_OGAM0` block is incomplete at the top of this chunk. Any per-instance completeness check must include earlier lines for its control, LUT, and RAMA start B definitions.
- The visible `MPCC_MCM0` block is incomplete at the bottom. A local parser will see `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31` without all four masks in this range.
- Some fields expose current-state mirrors, such as `*_MODE_CURRENT` and `*_SELECT_CURRENT`. Treating those as writable control fields without checking consuming code or hardware docs would be risky.
- RAM A and RAM B definitions are structurally similar but not interchangeable. Copy/paste mistakes between banks or between B/G/R channels would compile if names exist but program the wrong color channel or LUT bank.
- `MPCC_OGAM` and `MPCC_MCM_SHAPER` fields have similar region layouts but different control, LUT data width, and end-base mask widths; broad mechanical substitutions across these blocks can introduce subtle bitfield errors.

## Unresolved Cross-Chunk References

- Lines before 17714 contain the start of the `MPCC_OGAM0` address block, including definitions needed to make the `MPCC_OGAM0` group complete.
- Lines after 20202 contain the remaining masks for `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31`, later `RAMB_REGION_32_33` definitions, and likely subsequent MCM/MPCC blocks.
- The corresponding register offsets and base indices are outside this file chunk, so absolute MMIO addresses cannot be resolved here.
- The actual code paths that program OGAM, MCM shaper, LUT, and gamut remap state are outside this generated header.
- The generator input or hardware register database is not visible, so field semantics beyond names, shifts, and masks remain inferred from naming and layout only.


### chunk_b74a5ab6c016_0009 lines 20203-22666

# Chunk Research: chunk_b74a5ab6c016_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 20203-22666

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants for MPCC MCM register fields, mostly for color-management blocks attached to MPCC instances 0, 1, and the beginning of instance 2. There is no executable C in this range; the functional surface is the compile-time API of `*_SHIFT` and `*_MASK` macros consumed by AMD display register helpers.

The range contains 2,071 `#define` entries: about 1,034 shift definitions and 1,049 mask definitions. The source line range starts inside `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31` and ends on the comment for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33`, before that register's field macros.

## Register API Surface

The exported API is a set of macro names with this shape:

- `MPCC_MCM<n>_<REGISTER>__<FIELD>__SHIFT`, giving the field bit offset.
- `MPCC_MCM<n>_<REGISTER>__<FIELD>_MASK`, giving the 32-bit field mask.

Visible register families include:

- Tail of `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31` and complete `REGION_32_33`, covering shaper RAMB exponential region LUT offsets and segment counts.
- `MPCC_MCM0` 3D LUT control/data registers: `3DLUT_MODE`, `3DLUT_INDEX`, `3DLUT_DATA`, `3DLUT_DATA_30BIT`, `3DLUT_READ_WRITE_CONTROL`, output normalization, RGB output offset/scale, fast-load select, and fast-load status.
- `MPCC_MCM0` and `MPCC_MCM1` 1D LUT controls: mode/select/current-state fields, LUT index/data, LUT write/read/host/config controls, RAMA/RAMB start/end/slope/base/offset registers, and paired region registers `0_1` through `32_33`.
- `MPCC_MCM0` and `MPCC_MCM1` gamut remap controls: first and second remap coefficient formats, modes/current modes, and matrix coefficient pairs `C11..C34` for bank `A` and bank `B`.
- `MPCC_MCM0` and `MPCC_MCM1` memory power control fields for shaper, 3D LUT, and 1D LUT memories: force, disable, low-power mode, and state fields.
- Full `MPCC_MCM1` shaper block: shaper control, RGB offsets, scales, LUT index/data/write controls, RAMA/RAMB start/end controls, and paired region registers `0_1` through `32_33`.
- Beginning of `MPCC_MCM2`: shaper control and RAMA/RAMB region macros, 3D LUT registers, 1D LUT control/data/control registers, and 1D LUT RAMA start/end/offset/region macros through `REGION_30_31`.

Common field packing patterns:

- Paired region registers usually pack even-region LUT offset at shift `0x0`, even-region segment count at `0xc`, odd-region LUT offset at `0x10`, and odd-region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- RGB start-control registers pack an 18-bit start value at shift `0x0` and a start segment at `0x14`, commonly masked by `0x0003FFFFL` and `0x07F00000L`.
- 1D LUT end-control registers split base/end/slope values across `END_CNTL1_*` and `END_CNTL2_*`; `END_CNTL2_*` uses low 16 bits for end and high 16 bits for slope.
- Gamut remap coefficient pair registers pack two 16-bit coefficients in low and high halves.
- Memory power control packs shaper, 3D LUT, and 1D LUT power controls/states across bits 0-29.

## Control Flow

There is no direct runtime control flow in this chunk. Downstream control flow is created by macro expansion in the AMD display code:

- DCN401 sources include `dcn_4_1_0_sh_mask.h` along with the matching `dcn_4_1_0_offset.h`.
- Resource setup initializes MPC register shift/mask structs from these macros through `SF(...)`/field-list macros.
- Runtime register helpers such as `REG_SET`, `REG_UPDATE`, `REG_UPDATE_2`, `REG_SET_4`, `REG_GET`, and `REG_WAIT` use the populated shift/mask tables to program hardware fields.
- Color programming code in `display/dc/mpc/dcn32/dcn32_mpc.c` uses these MPCC MCM fields for 1D LUT RAM selection/loading, shaper LUT programming, gamut remap setup, and memory power transitions.

The macro naming deliberately uses `MPCC_MCM0` in many shared field-list declarations even when runtime code indexes per-instance register arrays. The instance-specific copies visible here (`MPCC_MCM1`, `MPCC_MCM2`) must remain bit-layout-compatible with the generic field/mask structs.

## State

The chunk describes hardware state layout, not C variables. The state represented by these bitfields includes:

- Active/current modes for shaper, 3D LUT, 1D LUT, and gamut remap blocks.
- RAM bank selection and double-buffering state for LUT programming (`RAMA`/`RAMB`, select/current fields, write masks, read selectors, host selection).
- LUT payload index/data paths for 1D and 3D LUT uploads.
- Piecewise-linear region metadata: per-region LUT offsets, segment counts, start/end points, slopes, bases, and per-channel offsets.
- Gamut remap coefficient banks for first and second MPCC MCM remap matrices.
- Memory power control state for shaper, 3D LUT, and 1D LUT memories.
- Fast-load select/done/underflow status for MPCC MCM 3D LUT loading.

## Dependencies

Key local dependencies visible or implied by the chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` supplies matching register addresses and base indices; this chunk only supplies field positions.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes this header and initializes DCN401 MPC register/field tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h` and `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.h` define the field-list macros that select many of these MPCC MCM fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.c` contains the runtime register programming paths that consume the shift/mask values for LUT, shaper, gamut, and power operations.
- The generated header must stay synchronized with other DCN 4.1.0 ASIC register headers and with related generation output for offsets, masks, and base indices.

## Risks And Edge Cases

- The chunk begins mid-register at line 20203. The first three macros are only the mask tail of `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31`; its comment and shift macros are in the previous chunk. A per-file merge must join these boundaries before drawing conclusions about the whole register.
- The chunk ends on a comment for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` without its field macros. Consumers such as `dcn32_mpc.c` expect `REGION_32_33` as a region end register, so the next chunk is needed for the complete MPCC_MCM2 1D LUT RAMA definition.
- Many field layouts are repeated across MPCC instances. A single wrong copied mask or shift would compile cleanly but write the wrong hardware bits at runtime.
- Some field names end in `_MASK`, for example `MPCC_MCM_3DLUT_WRITE_EN_MASK` and `MPCC_MCM_1DLUT_LUT_WRITE_COLOR_MASK`. Their generated mask macros therefore contain `MASK_MASK`, which is intentional but easy to mishandle in scripts or manual reviews.
- Banked LUT controls require correct `RAMA`/`RAMB` selection and current-state reads. A mismatch between select fields and region-table masks can program the inactive bank or expose partially loaded color tables.
- Memory power-control masks are used in wait/update sequences. Incorrect force/disable/state bit positions could hang a wait loop or leave color memories powered down while later LUT programming assumes them active.
- Cross-generation comparison shows similar fields in other DCN headers, but DCN 4.1.0 must be treated as authoritative for DCN401; copying values from DCN 4.2 or DCN 3.x would be unsafe without ASIC documentation or generated-source validation.

## Unresolved Cross-Chunk References

- Earlier lines before 20203 contain most of the `MPCC_MCM0` shaper definitions, including the beginning of `SHAPER_RAMB_REGION_30_31`.
- Lines after 22666 contain the missing macros for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` and the following `MPCC_MCM2` 1D LUT RAMB, gamut remap, memory power, and fast-load blocks.
- Other chunks in this same source file define MPCC MCM instances beyond the visible `0..2` subset and non-MPCC DCN register families.
- Complete behavior requires the matching offset header and the DCN401 resource/MPC field-list initialization, which are outside this oversized source-file chunk.


### chunk_0c49f05abcc6_0010 lines 22667-25168

# Chunk Research: chunk_0c49f05abcc6_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 22667-25168

## Scope

This chunk is a generated-style AMD DCN 4.1 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks. There are no functions, structs, enums, data objects, or executable statements in the requested range.

The visible API is the macro set used by AMDGPU display code to pack and unpack hardware register fields. The naming convention is consistent across the slice:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.

The chunk starts inside `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` and ends inside `ABM2_DC_ABM1_LS_PIXEL_COUNT`, so both boundaries are incomplete.

## API Surface

Major register families visible in this chunk:

- `MPCC_MCM2_*` continuation: tail of `1DLUT_RAMA_REGION_32_33`, the complete `1DLUT_RAMB` start/slope/base/end/offset/region definitions, first and second gamut remap coefficient format/mode and coefficient pairs, MCM memory power controls, and 3DLUT fast-load select/status flags.
- Address block `dcn_dcec_mpc_mpcc_mcm3_dispdec`: `MPCC_MCM3_*` shaper controls, offsets, scales, LUT index/data/write masks, shaper RAMA/RAMB region programming, 3DLUT mode/index/data/read-write/out scaling controls, 1DLUT controls/data, first/second gamut remap definitions, memory power controls, and 3DLUT fast-load status.
- Address block `dcn_dcec_mpc_mpc_ocsc_dispdec`: `MPC_OUT0` through `MPC_OUT3` mux and denormalization controls, output CSC coefficient format bits, and per-output CSC mode and matrix coefficient pairs.
- Address blocks `dcn_dcec_opp_abm0_dispdec`, `dcn_dcec_opp_abm1_dispdec`, and start of `dcn_dcec_opp_abm2_dispdec`: repeated ABM/PWM/HGLS macro sets for backlight duty levels, ABM enable and auto-update controls, sample-rate counters, group locks, ACE controls/data, HGLS read-progress and missed-frame bits, histogram controls, luma statistics, HG/LS sample rates, histogram bin shift/index registers, indexed histogram result access, and BL master lock.

Common bit layouts in this slice include:

- paired 16-bit coefficient fields with masks `0x0000FFFFL` and `0xFFFF0000L`;
- 9-bit LUT offsets and 3-bit segment counts for region-pair registers;
- 17- to 19-bit PWM, offset, and LUT data fields;
- high-bit lock/update/status flags using masks such as `0x80000000L`, `0x40000000L`, and `0x20000000L`;
- full 32-bit data/result fields using `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The effective usage flow is compile-time substitution:

1. DCN display implementation code includes this header through the ASIC register include stack.
2. Register access helpers combine caller-provided values with the matching `__SHIFT` and `_MASK` macros.
3. The resulting bit patterns are written to, or decoded from, memory-mapped display hardware registers.

Hardware sequencing is implied by the register names and fields rather than implemented here. Fields such as `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, `*_IGNORE_MASTER_LOCK_EN`, `*_READBACK_DB_REG_VALUE_EN`, and `*_MISSED_FRAME_CLEAR` indicate that consumers must coordinate writes with double-buffered register updates, frame boundaries, and hardware readback/clear semantics outside this header.

## State Model

This header owns no C state. It describes symbolic views of hardware-backed state:

- MPCC MCM state: shaper LUT mode/current mode, shaper RAM region configuration, 1D/3D LUT host data paths, gamut remap coefficient banks, memory power state/force/disable fields, and fast-load completion/underflow status.
- MPC output state: mux source selection, rate/flow-control status and acknowledgements, denormalization clamp min/max values, denorm mode, output CSC coefficient format, CSC enable/mode, and matrix coefficient values.
- ABM state: PWM ambient/user/target/current/final/minimum duty levels, ABM enable and auto-calculation controls, sample-rate counters, double-buffer/group locks, ACE PWL programming, HGLS read progress, histogram/luma statistics, histogram bin layout, result index/data, and backlight master lock.

The mutable state lives in the display engine registers. These macros are constants used to address individual fields safely.

## Dependencies

Direct dependencies are limited to the C preprocessor and downstream code that expects these exact generated names. The macros depend structurally on matching register address definitions elsewhere in the AMDGPU DCN register headers; this file provides field encodings but not register offsets.

Typical consumers are DCN MPCC/MCM, MPC output CSC, OPP ABM, and register-helper code that uses paired shift/mask symbols to read, modify, and write register fields. Hardware documentation or the generator database is the external source of truth for whether the numeric bit positions are correct.

## Risks

- Boundary incompleteness: line 22667 lacks the preceding comment and any earlier definitions for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33`; line 25168 stops before the masks for `ABM2_DC_ABM1_LS_PIXEL_COUNT`.
- Generated repetition risk: large repeated blocks for `MPCC_MCM2`/`MPCC_MCM3`, `MPC_OUT0`-`MPC_OUT3`, and `ABM0`-`ABM2` are vulnerable to silent generator or copy/paste errors where one mask or shift differs incorrectly.
- Lock/update sequencing risk: many fields represent hardware locks, update-pending bits, frame-start update selection, missed-frame status, and clear bits. Misusing these constants in consumers could cause stale double-buffered values or missed hardware updates.
- Width and signedness risk: masks use `L` suffixes, including high-bit and all-bit values such as `0x80000000L`, `0xFF000000L`, and `0xFFFFFFFFL`; callers should keep values in unsigned register-width types to avoid signed conversion surprises.
- Naming consistency risk: several ABM blocks retain internal field names such as `ABM1_*` even under `ABM0_*` and `ABM2_*` register prefixes. This is likely generated and intentional, but downstream code must reference the exact symbol names rather than infer instance-local field prefixes.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` and the broader `MPCC_MCM2` 1DLUT RAMA context.
- Next chunk must provide the remaining `ABM2_DC_ABM1_LS_PIXEL_COUNT` masks and the rest of the `ABM2` ABM/HGLS block.
- Whole-file analysis should correlate these field macros with the matching DCN 4.1 address header that defines register offsets.
- Runtime behavior and safe programming order for MCM LUTs, MPC output CSC, ABM locks, and HGLS/ACE updates must be resolved in the DCN implementation sources that consume these macros.


### chunk_5985611e1bcd_0011 lines 25169-27741

# Chunk Research: chunk_5985611e1bcd_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 25169-27741

## Scope

This chunk is a generated-style AMD DCN 4.1.0 register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, storage definitions, executable statements, branches, or loops.

The range starts in the tail of the `ABM2` adaptive-backlight block, covers the complete visible `ABM3` block, four repeated output-pixel-processor instance groups (`DPG`, `FMT`, `OPPBUF`, `OPP_PIPE`, and `OPP_PIPE_CRC` for instances 0-3), four `DSCRM` DSC-remapper blocks, top-level OPP masks, four `ODM` input blocks, the full `OTG0` timing-generator block, and the beginning of the `OTG1` timing-generator block through the first part of `OTG1_OTG_TRIGA_CNTL`.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants define packed bit positions and masks for 32-bit display hardware registers. The companion register offsets are not in this file; consumers combine these field constants with register-address macros from the matching DCN 4.1.0 offset header and with AMDGPU register access helpers such as `REG_SET`, `REG_SET_FIELD`, `REG_GET`, or generated register tables.

Major macro families in this chunk:

- `ABM2` tail masks for luma statistics, min/max pixel thresholds, histogram/luma sample-rate controls, histogram-bin shift/index/result windows, and the backlight master lock.
- Complete `ABM3` masks for PWM backlight levels, ambient/user/target/current/final/min duty-cycle values, ABM PWM control, group-2 register locking, ACE piecewise-linear controls, histogram/luma statistics, HGLS read progress, sample rates, histogram-bin access, and master locking.
- `DPG0`-`DPG3` display-pattern-generator masks for mode control, dynamic/ramp settings, pattern dimensions, RGB/YCbCr color values, offset segment, and status.
- `FMT0`-`FMT3` output formatter masks for component clamps, dynamic expansion, format control, bit-depth/truncation/dithering configuration, random seeds, clamp control, side-by-side stereo, 4:2:0 memory control, and 4:2:2 control.
- `OPPBUF0`-`OPPBUF3` output-buffer masks for OPP buffer enables/memory power state, 3D parameters, addressable buffer dimensions, and related control bits.
- `OPP_PIPE0`-`OPP_PIPE3` masks for OPP pipe clock gating and soft-reset style pipe controls.
- `OPP_PIPE_CRC0`-`OPP_PIPE_CRC3` masks for CRC enable/reset/selection, CRC masks, and RGB result registers.
- `DSCRM0`-`DSCRM3` masks for DSC-forwarding and stream-combiner/remapper selection fields.
- Top-level `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` masks for OPP clock gating/status, ABM selection, and ABM pipe enablement.
- `ODM0`-`ODM3` masks for OPTC input soft reset, underflow interrupt/status/clear bits, data-source selection, input segment selection, format/bytes-per-pixel, width configuration, clock control, memory mode/depth, and spare registers.
- `OTG0` masks for timing totals, blanking, syncs, trigger controls, force-count/flow/stereo/interlace controls, live status/readback, snapshots, interrupts, update locks, vertical interrupt positions, CRC windows/results, static-screen status, 3D structure, global-swap-lock and global-control windows, dynamic refresh rate controls, M_CONST DTO, request control, pipe update status, p-state, and spare register.
- `OTG1` begins a repeated timing-generator instance and includes masks from horizontal/vertical timing through the first `TRIGA` control field group at the chunk boundary.

## Control Flow

There is no software control flow in the chunk. Runtime control flow exists in driver code that includes this header and applies the macros during register read-modify-write sequences.

The implied hardware programming flow is:

1. Select the target register address or indexed-register offset from the matching DCN 4.1.0 offset definitions.
2. Use the appropriate `__SHIFT` and `_MASK` pair from this file to encode, update, or extract a field.
3. Preserve unrelated bits when programming partial-width fields.
4. For status/interrupt/lock fields, follow sequencing and polling rules from driver code or hardware specification, because this generated mask header does not encode access type or timing requirements.

The repeated instance layout is part of the control model. `DPG/FMT/OPPBUF/OPP_PIPE/CRC` instances 0-3 describe four OPP pipelines; `ODM0`-`ODM3` describe four OPTC input paths; `OTG0` and `OTG1` are timing-generator instances where `OTG1` continues beyond this chunk.

## State And Side Effects

The macros themselves define no runtime state and have no side effects. When consumed by driver code, they describe hardware state in the DC display pipeline:

- Backlight and adaptive-brightness state: ABM PWM levels, ABM enable/bypass bits, ambient/user level inputs, current/target duty cycle, ACE PWL tables, histogram/luma counters, min/max thresholds, sample-rate counters, read-progress/missed-frame status, and group/master locks.
- Pattern and formatter state: test-pattern enablement, ramp dimensions, output colors, clamp ranges, truncation, spatial/temporal dithering, pixel encoding, stereo packing, 4:2:0/4:2:2 controls, and formatter seeds.
- OPP buffer and pipe state: buffer enablement, memory power/ready state, pipe clock gating, resets, CRC selection/masks/results, and DSC forwarding.
- ODM input state: source selection from DPP/ODM/MPC paths, input segment selection, format and bytes-per-pixel, width configuration, input clock enable/status/reset, memory config, underflow status/current/int/clear bits, and pending double-buffer updates.
- OTG timing state: horizontal/vertical total and blank/sync coordinates, dynamic vertical total controls, trigger selection/status/clear, force-count events, flow control, stereo/interlace status, live HV counters, snapshots, vertical interrupts, CRC windows/results, static-screen detection, 3D structure controls, GSL/global-update lock windows, vstartup/vupdate/vready positions, dynamic refresh rate events, pipe update pending bits, p-state keepout, and OTG clock/reset/busy state.

Most values are subfields inside 32-bit registers. Full-width masks such as `0xFFFFFFFFL` appear for payload/result registers, while high-bit flags such as lock, busy, pending, and clear bits commonly use `0x80000000L` or other upper bits. Callers must treat the mask constants as unsigned 32-bit hardware fields even though the literals use the historical `L` suffix.

## Dependencies

This header segment depends on the companion DCN 4.1.0 register offset header for actual register addresses. The shift/mask names visible here correspond to register-name families that must be paired with matching offset macros such as `ABM3_*`, `DPG*_*`, `FMT*_*`, `OPPBUF*_*`, `OPP_PIPE*_*`, `OPP_PIPE_CRC*_*`, `DSCRM*_*`, `ODM*_*`, and `OTG*_*`.

Runtime consumers depend on AMDGPU display register helper infrastructure and generated DCN register tables that map these macros into concrete hardware programming paths. Likely consumer areas include adaptive backlight management, output-pixel-processor setup, formatter/dithering setup, CRC capture, DSC remapping, ODM composition, timing-generator programming, interrupt handling, dynamic refresh rate, global swap lock, and vblank/update-lock handling.

Semantic details not present in this file include reset values, legal enumerations, read-only/write-only/write-one-to-clear behavior, power-domain requirements, polling timeouts, and sequencing restrictions. Those details must come from the hardware register database/specification or from the DCN 4.1.0 display driver paths that use these masks.

## Risks And Invariants

- Generated-header fragility: incorrect shifts or masks compile cleanly but can misprogram hardware fields.
- Shift/mask pairing is mandatory. A field's `__SHIFT` must be used with the same register and field's `_MASK`; many repeated instance names differ only by numeric suffix.
- Instance repetition is intentional. `DPG0`-`DPG3`, `FMT0`-`FMT3`, `OPPBUF0`-`OPPBUF3`, `OPP_PIPE_CRC0`-`OPP_PIPE_CRC3`, `DSCRM0`-`DSCRM3`, and `ODM0`-`ODM3` should remain mechanically aligned unless the register spec says otherwise.
- Status and clear fields sit near interrupt-enable/type/status fields in several registers. The masks do not indicate whether a clear field is write-one-to-clear or whether status bits are sticky.
- Lock and pending bits appear throughout ABM, ODM, and OTG global/update controls. Driver code must avoid updating double-buffered fields in the wrong phase or while a lock/pending condition is active.
- Timing fields are narrow, commonly 15-bit X/Y/total fields with masks such as `0x00007FFF` and `0x7FFF0000`. Larger mode timings or malformed values must be validated outside this macro layer.
- The chunk includes `OTG0_OTG_DRR_CONTOL2`, preserving the generated register spelling `CONTOL2`. Consumers must use the generated name exactly rather than "correcting" it locally.
- High-bit and full-width masks with `L` literals can interact poorly with signed arithmetic if callers do not use the register helper macros or unsigned types.

## Unresolved Cross-Chunk References

- The range starts after the beginning of the `ABM2` block. Earlier `ABM2` control, ACE, HGLS, luma, and histogram definitions are outside this chunk.
- The file-level include guard, generator provenance, and preceding DCN 4.1.0 register families are outside this range.
- The matching DCN 4.1.0 offset header is required to map these shift/mask macros to concrete register addresses.
- Driver source files are required to explain which fields are actively programmed, which status bits are polled or cleared, and which legal values are used for enumerated fields.
- `OTG1_OTG_TRIGA_CNTL` is incomplete at the chunk boundary: the range includes its shifts through `OTG_TRIGA_CLEAR__SHIFT` but the corresponding masks and later `OTG1` timing-generator registers are in the following chunk.
- Later chunks are needed for the rest of `OTG1` and any additional `OTG2`/`OTG3` instance blocks that mirror `OTG0`.


### chunk_f2d809654dc4_0012 lines 27742-30211

# Chunk Research: chunk_f2d809654dc4_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 27742-30211

## Scope

This chunk is a generated-style slice of the AMD DCN 4.1.0 shift/mask register header. It defines preprocessor constants for bit positions and bit masks in OTG/OPTC timing-generator registers. There are no functions, structs, enums, global variables, conditionals, or executable statements in this range.

The visible range contains 1,062 `__SHIFT` macros and 1,074 `_MASK` macros. The mismatch is expected from chunk boundaries: the chunk begins with the mask half of `OTG1_OTG_TRIGA_CNTL`, whose shift macros are immediately before line 27742. The chunk ends cleanly at `OTG3_OTG_M_CONST_DTO0`.

The range starts inside the OTG1 block, completes the rest of OTG1, contains the full `dcn_dcec_optc_otg2_dispdec` address block, and contains the start through most of the `dcn_dcec_optc_otg3_dispdec` address block. OTG3 continues after this chunk with `OTG3_OTG_M_CONST_DTO1`, request/update/P-state/spare registers, and later register families.

## APIs And Data Defined

The exported API is a set of C preprocessor constants named:

- `<REGISTER>__<FIELD>__SHIFT`: right-shift amount for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field in the register value.

Consumers combine these with register offsets from the matching DCN 4.1.0 offset header and AMD display register helper macros to read, write, update, and poll individual hardware fields.

Major visible register families:

- Partial OTG1 trigger tail: `OTG1_OTG_TRIGA_CNTL` masks are present at the first lines, while its shift definitions are before the chunk. The complete `OTG1_OTG_TRIGA_MANUAL_TRIG` and `OTG1_OTG_TRIGB_*` definitions are visible.
- OTG1 timing and status control: force-count-now, flow control, master enable, output mux, DLPC resync snapshot, interlace controls/status, pixel readback, blank/active/sync status, current horizontal/vertical counters, frame/VF/HV counters, count reset/control, and manual force-vsync fields.
- OTG1 stereo and snapshot fields: stereo current eye, sync output/select, eye flag, force-next-eye pending, stereo-control line/polarity/enable fields, snapshot trigger/source/status/count fields, and snapshot position/frame fields.
- OTG1 interrupt and update fields: general OTG interrupt enable/status/clear/type fields, update lock, double-buffer point selection, master enable, three vertical interrupt position/control groups, and global sync/update/ready status fields.
- OTG1 CRC fields: CRC enable/control/select/pending bits, CRC0/CRC1 window A/B X/Y controls, CRC0-CRC3 readback data fields, CRC signature red/green/blue/control masks, and readback versions of the CRC window controls.
- OTG1 static screen, 3D, GSL, and global update fields: static-screen events, debounce, frame counters, 3D structure enable/force/current fields, GSL vsync gaps, master update mode, clock control, startup/update/ready parameters, master update lock, GSL control/window registers, VUPDATE keepout, and global control0-4 fields.
- OTG1 DRR and DTO tail: DRR timing interrupt status, V-total reach range/change limit, trigger window, average-frame state, V-total/VCOUNT last-used fields, M-const DTO phase/modulo, request control, pipe update status, P-state keepout/unblank/allow-width fields, and spare register.
- Complete OTG2 address block: line 28505 introduces `dcn_dcec_optc_otg2_dispdec`; OTG2 repeats the OTG timing, trigger, status, stereo, interrupt, CRC, static screen, 3D, GSL, global update, DRR, DTO, request, pipe update, P-state, and spare-register field definitions with `OTG2_` prefixes.
- Partial OTG3 address block: line 29373 introduces `dcn_dcec_optc_otg3_dispdec`; OTG3 repeats the same register pattern from H/V timing through `OTG3_OTG_M_CONST_DTO0`. The rest of the OTG3 tail is outside the requested range.

Common field patterns in this chunk include:

- Coordinate and timing ranges packed as low/high halves, typically `*_START` at shift `0x0` with mask `0x00007FFF` or `0x0000FFFF`, and `*_END` or upper values at shift `0x10` with mask `0x7FFF0000`, `0x03FF0000`, or `0xFFFF0000`.
- Event/interrupt control fields grouped as enable, type, occurred/status, clear, and mask bits.
- Write/control bits in high positions such as clear bits at shift `0x14`, trigger clear bits at `0x1f`, update-lock enables at `0x1f`, and status bits at `0x18` through `0x1f`.
- Repeated per-instance naming where OTG1, OTG2, and OTG3 field layouts are largely identical.

## Control Flow

There is no runtime control flow. The file segment has no preprocessor branching in the requested range.

The only ordering is generated register-map order:

1. Continue an already-open OTG1 block at the mask half of `OTG1_OTG_TRIGA_CNTL`.
2. Finish OTG1 trigger, timing, status, stereo, snapshot, interrupt, CRC, static-screen, GSL/global, DRR, DTO, request, pipe update, P-state, and spare definitions.
3. Define the full OTG2 address block in the same conceptual order.
4. Define the OTG3 address block through `OTG3_OTG_M_CONST_DTO0`.

Runtime sequencing, such as when to lock updates, clear events, poll status bits, enable interrupts, program DRR, or capture CRCs, is implemented by AMD display driver consumers outside this header.

## State And Data Effects

This chunk has no direct state effects. It does not access MMIO, allocate memory, mutate driver state, take locks, or issue hardware commands.

The macros indirectly affect display hardware state when included by driver code that programs OPTC/OTG registers. Incorrect values here would affect:

- Stream timing generation, blanking, sync, interlace, stereo, and 3D signaling for OTG1-OTG3.
- Trigger routing and manual trigger behavior for TRIGA/TRIGB paths.
- Interrupt delivery and clear/status handling for vertical interrupts, global sync events, vstartup, vupdate, vready, and DRR timing events.
- CRC capture windows, selected CRC sources, one-shot/continuous capture behavior, and CRC readback values.
- Global swaplock/genlock-style GSL coordination, master update locks, double-buffer update points, and VUPDATE keepout behavior.
- DRR V-total range, V-total change limits, trigger windows, last-used counters, and DTO phase/modulo programming.
- P-state keepout and unblank handling for OTG1/OTG2, with the OTG3 tail continuing outside this chunk.

Because this file exposes masks and shifts only, it must remain synchronized with the corresponding register-offset header and with consumer register tables that map logical timing-generator instances to `OTG1_`, `OTG2_`, or `OTG3_` macros.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` supplies the matching register offsets and base indices for these bitfield layouts.
- AMD display code includes DCN ASIC headers through generated register lists and register helper layers. Those helpers expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- OTG/OPTC implementation code in the AMD DC display stack uses these fields to program timing generators, update locks, global sync, CRC capture, DRR, interrupts, and pipe update status.
- The macro values depend on AMD's hardware register database. This source chunk alone cannot prove field access type, reset value, reserved-bit behavior, or legal enum values.
- The comments marking `addressBlock: dcn_dcec_optc_otg2_dispdec` and `addressBlock: dcn_dcec_optc_otg3_dispdec` show generated address-block boundaries, but the actual base addresses live in the offset/header and SOC register-access infrastructure.

## Risks And Invariants

- Boundary risk: line 27742 starts with `OTG1_OTG_TRIGA_CNTL` mask definitions. The paired `OTG1_OTG_TRIGA_CNTL__*__SHIFT` macros are before this chunk, so tools processing only this range will see masks without shifts for that register.
- Boundary risk: the OTG3 block is incomplete. This chunk stops after `OTG3_OTG_M_CONST_DTO0`; the matching `OTG3_OTG_M_CONST_DTO1`, request control, pipe update status, P-state, spare register, and any following blocks are after line 30211.
- The shift/mask pairs are a generated-header invariant. Most visible fields have both a `__SHIFT` and `_MASK` macro in the chunk; exceptions should be explained by chunk boundaries or by field names that intentionally include `MASK` as part of the register/field name.
- OTG1, OTG2, and OTG3 are highly repetitive. A single wrong instance prefix, bit shift, or mask can be difficult to spot by review and could route software to the wrong timing-generator field.
- Event clear fields, status fields, interrupt enable/type fields, and mask fields are adjacent and similarly named. Consumer code must distinguish write-one-to-clear style fields from read-only status and interrupt-mask controls using hardware documentation or established register helpers.
- Wide masks such as `0xFFFFFFFFL`, high-bit enables such as `0x80000000L`, and packed coordinate masks require consumers to preserve unrelated bits when updating a single field.
- Several names contain historical or generated spelling quirks, such as `OTG_DRR_CONTOL2`. Consumers must use the generated spelling exactly; "fixing" it locally would break macro lookup unless all generated tables are updated.
- Field widths alone do not encode valid value ranges or sequencing. For example, DRR, CRC, GSL, stereo, and master-update-lock programming likely requires ordering constraints that are not represented in this header.

## Unresolved Cross-Chunk References

- `OTG1_OTG_TRIGA_CNTL` shift definitions and the beginning of the OTG1 address block are before line 27742.
- The register offset macros for all fields in this chunk are outside this file, primarily in the matching DCN 4.1.0 offset header.
- The rest of `dcn_dcec_optc_otg3_dispdec` follows line 30211, starting with `OTG3_OTG_M_CONST_DTO1` and continuing through request/update/P-state/spare definitions analogous to OTG1 and OTG2.
- Earlier and later chunks are needed to confirm whether OTG0 and additional OTG instances have the same generated field layout.
- Consumer code and hardware documentation are needed to resolve access direction, reset values, enum meanings, write-one-to-clear behavior, polling requirements, and update-lock sequencing for the visible bitfields.


### chunk_2848bb3794ce_0013 lines 30212-32651

# Chunk Research: chunk_2848bb3794ce_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 30212-32651

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, calls, branches, loops, locks, allocations, or direct register reads/writes in this line range.

The range starts at the tail of the `OTG3` timing generator fields, covers OPTC miscellaneous and memory-power registers, then covers a complete `DP0` DisplayPort register family, a complete `DIG0` digital encoder/HDMI/HDCP/TMDS family, and the beginning of the `DP1` DisplayPort family through a partial `DP1_DP_MSO_CNTL1` definition.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Each hardware field is represented as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; fields whose hardware name already includes `MASK` produce names such as `*_MASK_MASK`.
- `OTG3_*` tail macros cover constant DTO modulo, horizontal duplicate request mode, pipe update pending status for flip/DC/cursor/vupdate keepout, p-state keepout/extend/unblank/min-width fields, and an OTG spare register.
- OPTC miscellaneous macros cover `GSL_SOURCE_SELECT`, `OPTC_DLPC_CONTROL`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`. These expose global swap lock ready/timing source selection, display clock gate/status/test-clock fields, ODM memory power force/disable/mode/status fields for memory banks 0-7, and spare bits.
- The `dcn_dcec_optc_optc_dcperfmon_dc_perfmon_dispdec` address block marker appears but has no register field macros in this chunk.
- `DP0_*` is a complete DisplayPort instance in this range. It covers link training/status, pixel format and MSA fields, lane config, video stream enable/defer/status, steer FIFO reset/overflow interrupt handling, video M/N timing, link framing, HBR2 eye/test pattern controls, video stream disable interrupts, DPHY controls/training symbols/8b10b/PRBS/scrambler/CRC/fast training, TU overflow and size, pixel-format double buffering, content-protection link verification pattern, secondary packet/audio/timestamp controls, MSE and MSO stream allocation, metadata transmission, ALPM and auxless ALPM controls, GSP8-GSP11 packet slots, GSP enable double-buffer status, stream/link symbol counters, and panel replay tunneling optimization controls.
- `DIG0_*` is a complete digital frontend/backend and HDMI/TMDS/HDCP instance in this range. It covers frontend source/stereo/bypass selection, frontend clock/reset/status, enable, output CRC, test/random pattern generation, FIFO control/status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet scheduling, HDMI double-buffer controls, ACR CTS/N programming and status for 32/44/48 kHz families, AFMT audio clock control, backend clock/reset/source/HPD and enable control, HDCP interrupt/status/I2C/local receiver data/DP status/clock/engine select fields, TMDS sync/control/DC-balance/generator fields, and DIG version.
- The `dcn_dcec_dio_dig0_hdcp2_hdcp2_dispdec` address block marker appears but contributes no field macros in this chunk.
- `DP1_*` begins the next DisplayPort instance and repeats the early-to-mid `DP0` layout through `DP1_DP_MSO_CNTL1`. Visible fields include link/video/MSA/lane/stream/FIFO/DPHY/TU/pixel-format/secondary-audio/MSE/MSO controls and status. The chunk ends before all `DP1_DP_MSO_CNTL1` masks are visible.

## Control Flow and Programming Model

This header has no executable control flow. The programming model is implied by field names and by how AMDGPU Display Core register helpers use generated shift/mask headers:

- Register access code elsewhere combines companion MMIO offsets with these masks and shifts to compose writes, extract status fields, update selected fields, poll pending bits, and acknowledge interrupt/status conditions.
- OTG3 and OPTC fields imply timing and synchronization maintenance around pipe updates, vupdate keepout, p-state keepout, global swap lock source selection, and ODM memory power control.
- DP stream setup is represented as a sequence of format/lane/MSA/framing/M/N programming, stream enable/defer control, DPHY training/scrambler/FEC/test pattern configuration, FIFO/TU monitoring, and status/interrupt acknowledgement.
- DP secondary-data programming uses enable/send/pending/active/deadline/line-number fields for audio, ASP/ATP/AIP/ACM/ISRC/MPG/GSP packets, metadata packets, MSO packet enables, and GSP slots 0-11.
- MST/MSE and MSO fields imply allocation-table programming, rate update, slot count/source/encryption setup, update triggering, status verification, and link timing observation.
- ALPM and auxless ALPM fields imply sleep/wakeup sequencing: program sleep repeats/delays/intervals/hold times/line numbers, request sleep or standby, request wakeup or FEC enable, optionally use immediate or hardware mode, then observe pending, state, or wakeup interrupt bits.
- DIG0/HDMI/TMDS fields imply encoder setup: select frontend source, configure clocks/resets/FIFO/test patterns, enable backend/HDMI/AFMT/TMDS paths, program HDMI packet schedules and ACR values, use double-buffer controls, and read status/CRC/HDCP/I2C results.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- OTG3 timing/update state for constant DTO, duplicate request mode, flip/DC/cursor/vupdate pending flags, p-state keepout and unblank behavior, and spare bits.
- OPTC/ODM miscellaneous state for GSL source routing, DLPC snapshot muxing, display clock gating/status, ODM memory bank power force/disable/status, unassigned/vblank power modes, and spare bits.
- DP0 and DP1 link/video state for link training completion, link status, pixel encoding and component depth, lane count, stream enable/defer/status, MSA colorimetry/misc/timing/VBID, M/N timing, HBLANK width, TU size and overflow, and stream/link symbol counters.
- DP0 and DP1 DPHY state for internal scrambler reset selection, FEC enable/readiness/status/ALPM disable behavior, scrambler selection, bypass/skew bypass, training pattern selection, 8b10b state, PRBS seed/selection, scrambler control, CRC enable/control/result/MST phase state, fast training status, BS/SR swap state, and HBR2 pattern control.
- DP0 and DP1 secondary-data state for stream packet enables, audio M/N and readback, timestamps, packet priority/version/channel override, framing windows, collision/audio mute status, metadata transmission, GSP slot line scheduling and send/pending/active/deadline state, GSP enable double-buffer pending state, and packet double-buffer state.
- DP0 and DP1 MST/MSO state for MSE rate, encryption readiness, stream allocation table entries and status, SAT update/keepout, MSE link timing, MSO SST-link count, and per-secondary-packet MSO enables.
- DP0 ALPM/auxless ALPM state for main-link PHY sleep/standby commands, pending bits, sleep pattern count, scrambled-zero controls, line references, wakeup and FEC line scheduling, hardware ALPM mode, current state, frame number, and wakeup interrupt state.
- DIG0 encoder state for source routing, stereo sync gating, digital bypass, frontend/backend clocks and resets, enable bits, output CRC settings/result, static/random test patterns, FIFO thresholds/status/errors, HDMI stream/control/status, packet scheduling, generic packet immediate sends and pending bits, HDMI double-buffer pending/taken/lock/disable state, ACR CTS/N values and readback, AFMT audio clock state, HDCP auth/I2C/local data/status state, TMDS control/sync/DC-balance state, generated TMDS control bits, and DIG type.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and AMD's generated ASIC register-header naming convention. It must be paired with companion DCN 4.1.0 register address/base-index headers that define the actual MMIO offsets for `OTG3`, `GSL_SOURCE_SELECT`, OPTC/ODM misc registers, `DP0`, `DIG0`, and `DP1`.

Expected consumers are AMDGPU Display Core register-access helpers and block-specific display code that use offset, mask, and shift triples to read, modify, or write hardware registers. This chunk does not define enum values, legal value ranges, reset defaults, units, alignment requirements, write-one-to-clear behavior, latch timing, or power/clock prerequisites.

## Risks

- The constants directly define MMIO bit placement. A wrong mask or shift can corrupt adjacent fields and cause display timing, link training, secondary packet, audio, HDCP, ALPM, or HDMI/TMDS failures.
- Many fields are status, interrupt, ack, clear, mask, pending, active, or double-buffer bits adjacent to normal configuration fields. Callers must preserve unrelated bits and follow hardware-specific clear/ack semantics that are not documented in this header.
- `ODM_MEM_PWR_CTRL2` is present only as a comment with no field macros in this range, which may be intentional reserved/generated output or may be defined elsewhere by address-only headers.
- The `dcn_dcec_optc_optc_dcperfmon_dc_perfmon_dispdec` and `dcn_dcec_dio_dig0_hdcp2_hdcp2_dispdec` address block markers have no visible field definitions here. Tools should not infer that the hardware blocks are absent.
- Repeated instance families invite table or copy/paste drift. `DP1` mirrors `DP0` at the beginning, but this chunk only covers `DP1` through part of MSO control, so instance comparisons require adjacent chunks.
- Multi-bit selectors expose width and position only. Meanings for source selects, lane counts, pixel encodings, packet types, DPHY training/test modes, MSE/MSO stream topology, ALPM timing units, HDCP status values, and TMDS generator modes must come from driver code or hardware documentation.
- High-bit and full-width masks use `L`-suffixed constants such as `0xFFFFFFFFL` and `0x80000000L`. Downstream code should treat these as unsigned MMIO bitfields and avoid signed-integer assumptions.

## Unresolved Cross-Chunk References

- Lines before 30212 contain the earlier `OTG3` timing generator definitions needed to understand the full OTG3 block.
- Lines after 32651 complete `DP1_DP_MSO_CNTL1`; the visible range includes shifts through `DP_MSO_SEC_ISRC_ENABLE__SHIFT` and masks through `DP_MSO_SEC_GSP7_ENABLE_MASK`, but the `DP_MSO_SEC_MPG_ENABLE_MASK` and `DP_MSO_SEC_ISRC_ENABLE_MASK` definitions are outside this chunk.
- Later chunks likely continue the rest of the `DP1` register family, including DB controls, metadata transmission, ALPM/auxless ALPM, GSP8-GSP11, symbol counters, and any DP1 panel replay fields analogous to `DP0`.
- Adjacent chunks are needed to compare whether `DP0` and `DP1` have identical generated layouts outside this range.
- Companion DCN 4.1.0 offset/base-index headers are required to bind these shift/mask macros to actual MMIO addresses.
- Driver source outside this header is required to resolve valid values, register sequencing, clock/power dependencies, interrupt clear semantics, double-buffer update behavior, and how these macros are grouped into register tables.


### chunk_28bd3ccf64a6_0014 lines 32652-35058

# Chunk Research: chunk_28bd3ccf64a6_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 32652-35058

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register-field bit shifts and masks, plus register and address-block comments. There are no C functions, structs, variables, conditionals, loops, or direct MMIO accesses in this range.

The visible API is the macro namespace consumed by AMDGPU display code through register helper macros that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants. In this tree, `dcn_4_1_0_sh_mask.h` is included by DCN401 resource, IRQ, GPIO, clock-manager, and DMUB source files.

The range contains 2,167 `#define` lines: 1,089 shift definitions and 1,078 mask definitions. It starts in the tail of `DP1_DP_MSO_CNTL1`, after most of that register's shifts and masks, and ends inside `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, before the rest of that register's shifts and all later masks.

## APIs And Register Blocks

### DP1 tail

Lines 32652-33060 finish the visible tail of `dcn_dcec_dio_dp1_dispdec`. The first two lines are only the final masks for `DP1_DP_MSO_CNTL1`, covering MSO secondary MPG and ISRC enable nibbles.

The rest of the visible DP1 tail defines:

- `DP1_DP_STEER_FIFO_CNTL`: compressed low-granularity mode and output pixels-per-cycle.
- `DP1_DP_SEC_CNTL2` through `DP1_DP_SEC_CNTL7`: GSP1-GSP7 send, pending, deadline-missed, any-line, PPS, line-number, double-buffer-disable, send-active, and send-in-idle fields.
- `DP1_DP_DB_CNTL`: DP packet double-buffer pending/taken/clear/lock/disable and vupdate double-buffer bits.
- `DP1_DP_MSA_VBID_MISC`: MSA stereo sync and VBID override/line reference fields.
- `DP1_DP_SEC_METADATA_TRANSMISSION`: secondary metadata packet enable, missed, line reference, and line-number fields.
- `DP1_DP_ALPM_CNTL` and `DP1_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`: ALPM enable/status, symbol timing, wakeup/FEC timing, hardware mode, current state, frame/line tracking, and wakeup interrupt fields.
- `DP1_DP_GSP8_CNTL` through `DP1_DP_GSP11_CNTL` and `DP1_DP_GSP_EN_DB_STATUS`: extended GSP8-GSP11 enable/send/line-number/status fields and GSP enable double-buffer pending bits.
- `DP1_DP_STREAM_SYMBOL_COUNT_*`, `DP1_DP_LINK_SYMBOL_COUNT_*`, and `DP1_DP_SYM8_ENC_VID_PANEL_REPLAY_CONTROL`: stream/link symbol counters and panel replay tunneling optimization fields.

These names are the DCN 4.1.0 field layout for the second visible DP stream/link encoder instance in this part of the file.

### DIG1 block

Lines 33061-33911 cover the `dcn_dcec_dio_dig1_dispdec` address block.

The DIG1 display encoder front-end and diagnostics registers include:

- `DIG1_DIG_FE_CNTL`, `DIG1_DIG_FE_CLK_CNTL`, and `DIG1_DIG_FE_EN_CNTL` for source selection, stereo sync, digital bypass, front-end mode, clock enables, soft reset, and front-end enable.
- `DIG1_DIG_OUTPUT_CRC_CNTL` and `DIG1_DIG_OUTPUT_CRC_RESULT` for output CRC selection and result readback.
- `DIG1_DIG_CLOCK_PATTERN`, `DIG1_DIG_TEST_PATTERN`, and `DIG1_DIG_RANDOM_PATTERN_SEED` for test-pattern generation.
- `DIG1_DIG_FIFO_CTRL0` and `DIG1_DIG_FIFO_CTRL1` for FIFO enable/reset, read level, pixel rate, reset-done/error status, calibration, and min/max/overwrite levels.
- `DIG1_DIG_BE_CLK_CNTL`, `DIG1_DIG_BE_CNTL`, and `DIG1_DIG_BE_EN_CNTL` for back-end clock, source/output mode, and enable fields.
- `DIG1_AFMT_CNTL` and `DIG1_DIG_VERSION` for audio formatter state and DIG type.

The HDMI packet/control portion defines field layouts for:

- `DIG1_HDMI_METADATA_PACKET_CONTROL`, `DIG1_HDMI_CONTROL`, `DIG1_HDMI_STATUS`, `DIG1_HDMI_AUDIO_PACKET_CONTROL`, `DIG1_HDMI_ACR_PACKET_CONTROL`, and `DIG1_HDMI_VBI_PACKET_CONTROL`.
- `DIG1_HDMI_INFOFRAME_CONTROL0` and `CONTROL1`.
- `DIG1_HDMI_GENERIC_PACKET_CONTROL0` through `CONTROL10`, including send/continuous/line-reference/update-lock fields, generic packet line fields, missed/deadline fields, double-buffer control, and generic packet line numbers.
- `DIG1_HDMI_GC`, `DIG1_HDMI_DB_CONTROL`, HDMI ACR N/CTS programmed values for 32/44/48 kHz families, and ACR sent-value status registers.

The HDCP and TMDS portion defines:

- `DIG1_HDCP_INT_CONTROL`, `LINK0_STATUS`, `LINK1_STATUS`, `I2C_CONTROL_0`, `I2C_CONTROL_1`, `I2C_STATUS`, `RESET`, `DP_STATUS`, `CLK_CNTL`, and `ENGINE_SELECT`.
- `DIG1_HDCP_RECV_PORT_LOCAL_DATA0` through `LOCAL_DATA20`, exposing BKSV, RI, PJ, AKSV, AINFO, AN, V hash, BCAPS, BSTATUS, and DP BINFO data windows for HDCP link data.
- `DIG1_TMDS_*` control, feedback, stereo sync, sync character, control-bit, DC-balancer, and generated control-symbol registers.

The adjacent `dcn_dcec_dio_dig1_hdcp2_hdcp2_dispdec` address-block comment is present but has no visible field definitions in this chunk.

### DP2 block

Lines 33915-34853 cover a complete visible `dcn_dcec_dio_dp2_dispdec` block. It mirrors the DP stream/link encoder schema for the next DP instance.

The DP2 block provides field macros for:

- Link and stream setup: `DP2_DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_MSA_COLORIMETRY`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_MSA_MISC`, `DP_VID_TIMING`, `DP_VID_N`, `DP_VID_M`, `DP_LINK_FRAMING_CNTL`, `DP_HBR2_EYE_PATTERN`, `DP_VID_MSA_VBID`, and `DP_VID_INTERRUPT_CNTL`.
- PHY training and diagnostics: `DP_DPHY_INTERNAL_CTRL`, `DP_DPHY_CNTL`, training-pattern selection, `DP_DPHY_SYM0` through `SYM2`, 8b/10b control, PRBS, scrambler, CRC enable/control/result, MST CRC control/status, fast training, transfer-unit overflow/size, bit/symbol swap, and HBR2 pattern control.
- Pixel-format double buffering and content-protection link verification: `DP_PIXEL_FORMAT_DB_CNTL` and `DP_CP_LINK_VERIFICATION_PATTERN`.
- Secondary data and audio: `DP_SEC_CNTL`, `DP_SEC_CNTL1` through `CNTL7`, `DP_SEC_FRAMING1` through `FRAMING4`, audio N/M and readback registers, timestamp, packet control, metadata transmission, and GSP8-GSP11 control/status.
- MST/MSA/MSO and timing: `DP_MSE_RATE_CNTL`, `DP_CP_MSE_STATUS`, `DP_MSE_RATE_UPDATE`, `DP_MSE_SAT0` through `SAT2` and status registers, `DP_MSE_LINK_TIMING`, `DP_MSE_MISC_CNTL`, MSA timing parameter registers, `DP_MSO_CNTL`, and `DP_MSO_CNTL1`.
- ALPM and counters: `DP_ALPM_CNTL`, `DP_AUXLESS_ALPM_CNTL1` through `CNTL5`, stream/link symbol counters, and panel replay tunneling optimization fields.

### DIG2 start

Lines 34854-35058 begin the `dcn_dcec_dio_dig2_dispdec` block. The visible part includes the same DIG front-end, FIFO, CRC, test-pattern, and HDMI base controls as DIG1 through the first part of `DIG2_HDMI_GENERIC_PACKET_CONTROL0`.

The chunk includes complete definitions for `DIG2_DIG_FE_CNTL`, `DIG_FE_CLK_CNTL`, `DIG_FE_EN_CNTL`, `DIG_OUTPUT_CRC_*`, `DIG_CLOCK_PATTERN`, `DIG_TEST_PATTERN`, `DIG_RANDOM_PATTERN_SEED`, `DIG_FIFO_CTRL0`, `DIG_FIFO_CTRL1`, `HDMI_METADATA_PACKET_CONTROL`, `HDMI_CONTROL`, `HDMI_STATUS`, `HDMI_AUDIO_PACKET_CONTROL`, `HDMI_ACR_PACKET_CONTROL`, `HDMI_VBI_PACKET_CONTROL`, and HDMI infoframe controls. It stops after `DIG2_HDMI_GENERIC_PACKET_CONTROL0__HDMI_GENERIC3_SEND__SHIFT`; later generic-packet shifts and masks are outside this chunk.

## Control Flow

There is no executable control flow in this header slice. All behavior is deferred to source files that include this generated header, combine these constants with matching register offsets, and use AMD display register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SE_SF`, `LE_SF`, `HWS_SF`, or IRQ/GPIO table macros.

The field names imply hardware programming flows for DP link setup, PHY training, stream enable/disable, secondary-data packet sending, GSP packet scheduling, MSO/MST allocation, ALPM entry/wakeup, HDMI packet generation, ACR/audio timing, HDCP link status/data handling, TMDS symbol generation, CRC/test-pattern diagnostics, FIFO calibration, and DIG clock/reset sequencing. Ordering, polling, locking, write-one-to-clear behavior, and side effects are not encoded here.

## State

The chunk defines immutable compile-time constants. The mutable state described by those constants lives in DCN hardware registers:

- Configuration state: DIG source selection, clock enables, soft reset, front/back-end enable, DP stream enable, pixel format, MSA/MST/MSO timing, PHY training controls, HDMI scrambling/deep color/Dolby Vision/TMDS fields, packet line numbers, GSP enables, ALPM timing, HDCP clocks/resets, and TMDS generated symbols.
- Status state: DP link status, stream status, FIFO reset/error/calibration, HDMI packet errors, HDCP interrupt/status bits, DP secondary-data pending/deadline/send-active bits, ALPM current state, wakeup interrupt status, link/stream symbol counters, CRC result validity, and MST CRC/fast-training status.
- Interrupt and clear/ack state: DP video-stream disable ack/mask, FIFO overflow ack/mask, fast-training ack/mask, ALPM wakeup interrupt clear/mask, HDMI error ack/mask, HDCP interrupt ack/masks, and DP/GSP double-buffer pending/taken/clear fields.
- Data windows: DP audio M/N values and readbacks, MSE slot allocation table fields, CRC result bytes, HDMI ACR N/CTS values and sent-value readbacks, HDCP receiver-port data, TMDS sync/control patterns, and full-register counters.

The symbols are untyped preprocessor constants, so consumers must pair each `_SHIFT` and `_MASK` with the correct register, instance, and ASIC generation.

## Dependencies

- Depends on the companion DCN 4.1.0 register offset/header definitions for actual register addresses; this `_sh_mask` file only defines bit positions and masks.
- Depends on AMDGPU display register helper conventions that construct names in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Depends on DCN401 resource, IRQ, GPIO, clock-manager, DMUB, link-encoder, stream-encoder, HDCP, HDMI, DP, and ALPM code to apply sequencing and interpret the fields.
- Depends on generated ASIC register specifications. The repeated DP1/DP2 and DIG1/DIG2 schemas indicate this file should be regenerated from authoritative hardware descriptions rather than hand-edited.
- Depends on adjacent chunks for complete boundary registers: the beginning of `DP1_DP_MSO_CNTL1` is before this chunk, and the remainder of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` is after this chunk.

## Risks

- Chunk boundaries are not register boundaries. The first two lines are only trailing masks from `DP1_DP_MSO_CNTL1`, and the last line is only one early shift from `DIG2_HDMI_GENERIC_PACKET_CONTROL0`.
- Repeated instance blocks are easy to confuse. `DP1`/`DP2` and `DIG1`/`DIG2` have highly similar field layouts, so an instance-number typo can compile while targeting the wrong display pipe.
- Generated field names that already contain `MASK` become macros ending in `_MASK_MASK`, such as interrupt-mask fields. Consumers must distinguish the generated suffix from the field's semantic name.
- High-bit and full-width masks such as `0x80000000L` and `0xFFFFFFFFL` are `long` literals representing register bit patterns. Code that treats them as signed arithmetic values could mis-handle sign or width.
- Send, pending, active, deadline-missed, ack, clear, reset, and double-buffer fields likely have hardware side effects. The header cannot enforce safe ordering, polling, or write-one-to-clear semantics.
- HDMI/DP packet, ACR/audio, GSP, HDCP, ALPM, MSO, MST, and PHY-training fields are timing-sensitive. Incorrect values can cause intermittent display, audio, link-training, content-protection, or low-power-state failures rather than immediate build errors.
- Manual edits to this generated header risk desynchronizing shift/mask values from offsets, defaults, other generated register headers, and cross-generation register tables.

## Unresolved Cross-Chunk References

- `DP1_DP_MSO_CNTL1` starts before line 32652. The chunk only includes `DP_MSO_SEC_MPG_ENABLE_MASK` and `DP_MSO_SEC_ISRC_ENABLE_MASK`; all earlier shifts and masks for GSP2-GSP7 enable fields are outside this range.
- Earlier `DP1` link, stream, PHY, MST/MSA/MSO, DSC, and secondary-data base registers are before this chunk and are needed to reconstruct the full DP1 instance.
- The `dcn_dcec_dio_dig1_hdcp2_hdcp2_dispdec` address block is only visible as comments here; any actual HDCP2 register definitions, if present, are outside this visible slice.
- `DIG2_HDMI_GENERIC_PACKET_CONTROL0` continues after line 35058. The remaining generic3 fields, generic4-generic7 fields, and all visible masks for this register are outside this chunk.
- Later DIG2 HDMI generic packet controls, HDMI DB/ACR values, HDCP, TMDS, and DIG version definitions continue after this range.
- Actual runtime usage, sequencing, and locking for these fields must be resolved in AMDGPU display source files that include this generated header.


### chunk_e97bbf1a7db9_0015 lines 35059-37477

# Chunk Research: chunk_e97bbf1a7db9_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 35059-37477

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for display encoder, HDMI, HDCP, TMDS, and DisplayPort hardware registers. There are no functions, structs, enums, variables, includes, executable statements, or direct MMIO offsets in this range.

The range starts inside `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, after earlier slot-0 through slot-3 shift definitions. It ends inside `DIG3_TMDS_CTL2_3_GEN_CNTL`, before that register's remaining shift and mask definitions. Within the requested lines there are 2,160 `#define` entries: 1,080 shift macros and 1,080 mask macros.

## APIs And Register Contracts

The exported API is the generated macro namespace consumed by AMDGPU/DC register access helpers:

- `...__SHIFT` gives the least-significant bit position for a hardware register field.
- `..._MASK` gives the raw 32-bit field mask, usually with an `L` suffix.
- Prefixes encode hardware instance and block, notably `DIG2_`, `DP3_`, and `DIG3_`.

Major visible register groups:

- `DIG2` HDMI generic packet tail: generic packet slot controls for slots 3-14, immediate-send and pending bits for slots 0-14, AVMUTE/general-control fields, per-slot line-number controls, per-slot enable double-buffer pending status, and HDMI double-buffer lock/taken/pending fields.
- `DIG2` HDMI audio and clocking: ACR CTS/N fields for 32/44/48 kHz families, ACR readback status, AFMT audio clock enable/on bits, backend clock/reset/mode fields, backend source/HPD selection, and backend enable.
- `DIG2` HDCP and TMDS: HDCP interrupt control, link0/link1 authentication status, I2C control/status, receiver-port local data windows for BKSV/RI/PJ/AKSV/AINFO/AN/V/Bcaps/Bstatus/Binfo, DP bootstrap status, HDCP clock/engine selection, and TMDS control-character, feedback, sync pattern, DC-balancer, and control-bit generator fields.
- `DP3` DisplayPort block under `dcn_dcec_dio_dp3_dispdec`: link count/rate, pixel format, MSA colorimetry/misc/timing/VBID fields, stream enable/defer/status fields, steer FIFO, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training fields, TU and pixel-format double-buffer controls, content-protection verification pattern, secondary data packet controls, DP audio M/N/timestamp fields, MST/MSE allocation and status, MSO controls, DB controls, metadata, ALPM/AUX-less ALPM, GSP8-GSP11 controls, symbol counters, and panel replay tunneling optimization controls.
- `DIG3` frontend and HDMI block under `dcn_dcec_dio_dig3_dispdec`: frontend source/stereosync/bypass controls, frontend clocks/reset/status, output CRC, clock/test/random pattern fields, FIFO control/status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet fields, HDMI double-buffer controls, ACR values, AFMT audio clock, backend controls, HDCP controls/status/data windows, and TMDS fields through the start of control lanes 2/3 generation.

## Control Flow

There is no local control flow. The file order follows generated hardware block order:

1. Finish the visible tail of `DIG2` HDMI generic packet, HDMI audio/ACR, backend, HDCP, and TMDS register fields.
2. Mark an HDCP2 address block for `DIG2`; no HDCP2 field macros are visible in this exact range before the next block marker.
3. Define the `DP3` DisplayPort register field macros, including link/stream, DPHY, secondary-data, MSE/MSO, ALPM, GSP, counter, and panel replay fields.
4. Define the beginning and most of the `DIG3` display encoder/HDMI/HDCP/TMDS register field macros.
5. Stop partway through `DIG3_TMDS_CTL2_3_GEN_CNTL`.

Runtime sequencing is external. Driver code includes this header, selects a companion register offset, uses the matching shift/mask macros to pack or extract fields, performs MMIO reads/writes, polls status bits, and acknowledges or clears hardware events according to register semantics not encoded here.

## State And Data Effects

This chunk allocates no storage and mutates no software state. It describes stateful hardware fields that downstream code may access:

- HDMI packet state: generic packet send/continuous/line-reference/update-lock controls, immediate-send request and pending bits, packet line numbers, enable double-buffer pending status, and HDMI DB lock/taken/pending/vupdate state.
- HDMI audio/video control state: AVMUTE, packing/default phase, ACR CTS/N values and readbacks, AFMT audio clock state, HDMI status flags, audio/ACR/VBI/infoframe control, metadata packet control, scrambling/deep-color/error flags, and FIFO error status.
- DIG encoder state: frontend source selection, stereosync gate, digital bypass, frontend/backend clocks and soft resets, backend source/HPD selection, output CRC, test pattern, clock pattern, random pattern seed, FIFO readiness/overflow/underflow, and backend enable.
- HDCP state: authentication success/failure interrupts, ACK/mask fields, link0/link1 authentication status, I2C transfer request/done/error/retry state, deauthentication triggers, receiver local data mirrors, DP bootstrap status, HDCP clocks, and engine selection.
- TMDS state: sync phase, control-character enablement, feedback selection/delay, stereosync control selection, sync character patterns, CTL bits, DC-balancer controls, DC-balance characters, and generated control-lane data selection/delay/invert/modulation/feedback/pattern fields.
- DP3 link state: stream enable/status, pixel format, TU overflow/size, M/N video timing, link framing, DPHY FEC/scrambler/training/test/CRC/fast-training controls, secondary packet transmission/collision/deadline state, audio M/N/timestamp, MST/MSE slot allocation and encryption flags, MSO mode/slice controls, ALPM and AUX-less ALPM handshakes, GSP8-GSP11 packet controls, symbol counters, and panel replay tunneling optimization.

Some fields are command, sticky status, or handshake bits rather than passive configuration. Names such as `*_SEND`, `*_PENDING`, `*_ACK`, `*_CLR`, `*_TAKEN`, `*_LOCK`, `*_DISABLE`, `*_STATUS`, `*_DONE`, and `*_DEADLINE_MISSED` imply access side effects that must be supplied by hardware documentation and external driver code.

## Dependencies

- This header slice depends only on the C preprocessor and the file-level generated-header context outside the requested lines.
- The macros must be paired with companion DCN 4.1.0 register address/base-index definitions, likely from the matching generated `dcn_4_1_0_d.h` style header. This chunk provides bit layouts but no MMIO addresses.
- Consumers are AMDGPU/DC display register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing/extraction macros, or equivalent MMIO read/write paths.
- Semantic correctness depends on AMD DCN 4.1.0 ASIC register metadata. Reset values, valid enum values, access permissions, reserved bits, write-one-to-clear behavior, and ordering constraints are not represented in this file.
- Repeated hardware instances depend on prefix consistency. The `DIG2` and `DIG3` definitions are parallel encoder instances, while `DP3` is the DisplayPort instance associated with the third DP block.

## Risks And Invariants

- Boundary risk: the chunk is not self-contained. It starts after the beginning of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` and ends before completing `DIG3_TMDS_CTL2_3_GEN_CNTL`.
- Every `SHIFT` and `MASK` pair must agree on offset and width. A wrong value compiles cleanly but can corrupt adjacent register fields during read-modify-write operations.
- Repeated slot fields are visually dense. HDMI generic packet slots 0-14, DP GSP slots 0-11, MSE SAT sources 0-5, and HDCP link0/link1 data windows are easy to mis-index in manual edits or usage sites.
- Repeated encoder blocks should remain structurally consistent between `DIG2` and `DIG3` where hardware metadata says they are equivalent. Apparent divergence should be checked against adjacent chunks before assuming an intentional hardware difference.
- Command and acknowledge fields can have side effects on write. Treating `ACK`, `CLR`, `SEND`, `DEAUTHENTICATE`, `RESET`, `UPDATE`, or `TAKEN_CLR` bits as ordinary cached configuration can drop events, prematurely clear status, or trigger hardware transactions.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, and `0xFFF00000L` rely on callers using suitable register-width integer types. Ad hoc signed arithmetic or tooling can misinterpret these constants.
- Manual edits are high risk because the file appears generated and feeds low-level display hardware programming paths.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, including its register comment and earlier slot shift definitions before `HDMI_GENERIC3_CONT`.
- The following chunk contains the remaining `DIG3_TMDS_CTL2_3_GEN_CNTL` shift/mask definitions after `TMDS_CTL3_FB_SYNC_CONT`, plus subsequent `DIG3` TMDS/DIG fields.
- The `dcn_dcec_dio_dig2_hdcp2_hdcp2_dispdec` address-block marker is visible, but any concrete HDCP2 field definitions for that block are outside this exact range.
- Register offsets, base-index macros, and address-block base definitions are outside this mask header slice, so this chunk alone cannot map any field to an MMIO address.
- Runtime usage sites are outside this header. They are required to determine which fields are actively used by DCN 4.1.0 display bring-up, HDMI packet programming, HDCP authentication, DP link training, MST/MSO allocation, ALPM handling, and panel replay.
- Hardware metadata is outside the chunk; valid field values, reset defaults, access modes, and side-effect rules remain unresolved.


### chunk_f7626eb4b5b7_0016 lines 37478-39905

# Chunk Research: chunk_f7626eb4b5b7_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 37478-39905

## Scope And Role

This chunk is part of AMD DCN 4.1.0's generated `*_sh_mask.h` register-field header. It contains preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, executable branches, storage definitions, or direct register accesses in this range.

The visible API is the macro namespace consumed by AMDGPU display register helpers. The chunk starts in the tail of `DIG3_TMDS_CTL2_3_GEN_CNTL`, covers `DIG3_DIG_VERSION`, audio formatter instances `AFMT0` through `AFMT3`, DME/VPG instances `0` through `3`, the DOUT I2C block, miscellaneous DIO status/power/clock/reset fields, DIG stream mapper controls for DIG0-DIG6, and the beginning of shared DCIO/UNIPHY routing. It ends after the first field shift of `UNIPHYB_CHANNEL_XBAR_CNTL`.

## APIs And Register Macro Surface

The chunk exposes the end of a DIG3 TMDS control register and a small DIG3 version surface:

- `DIG3_TMDS_CTL2_3_GEN_CNTL`: visible shifts and masks for TMDS control lanes 2 and 3 data select, delay, invert, modulation, feedback path, continuous feedback sync, and pattern output enable.
- `DIG3_DIG_VERSION`: `DIG_TYPE` shift and mask.

The AFMT blocks repeat the same audio formatter register families for `AFMT0`, `AFMT1`, `AFMT2`, and `AFMT3`:

- ACP and VBI packet setup: `AFMT*_AFMT_ACP` and `AFMT*_AFMT_VBI_PACKET_CONTROL` define ACP type/dependent bytes, ACP source, HDMI audio packets per line, and maximum packet send control.
- Audio packet and infoframe payloads: `AFMT*_AFMT_AUDIO_PACKET_CONTROL2`, `AFMT*_AFMT_AUDIO_INFO0`, and `AFMT*_AFMT_AUDIO_INFO1` define layout override/select, channel enables, DP audio stream ID, HBR/60958 overrides, checksum, channel count/type/extension, channel allocation, level shift, downmix inhibit, and LFE playback level.
- IEC 60958 channel status: `AFMT*_AFMT_60958_0`, `_1`, and `_2` define channel status flags, category/source/channel numbers, sampling frequency, clock accuracy, word length, original sampling frequency, valid L/R bits, and channel numbers 2-7.
- Test and CRC support: `AFMT*_AFMT_AUDIO_CRC_CONTROL`, `AFMT*_AFMT_AUDIO_CRC_RESULT`, and `AFMT*_AFMT_RAMP_CONTROL0` through `3` define CRC enable/source/channel/count/result, audio ramp min/max/inc/dec counts, sign, and test-channel disable bits.
- Runtime control/status: `AFMT*_AFMT_STATUS`, `AFMT*_AFMT_AUDIO_PACKET_CONTROL`, `AFMT*_AFMT_INFOFRAME_CONTROL0`, `AFMT*_AFMT_AUDIO_SRC_CONTROL`, and `AFMT*_AFMT_MEM_PWR` define audio enable/HBR/FIFO/change status, sample-send and acknowledgement controls, audio infoframe source/update, source selection, and formatter memory power force/disable/state/default low-power fields.

DME and VPG macros repeat for display instances `0` through `3`:

- `DME*_DME_CONTROL` and `DME*_DME_MEMORY_CONTROL`: metadata HUBP requestor ID, metadata engine enable, stream type, double-buffer pending/taken/clear/disable, missed transmission status/clear, and DME memory power controls.
- `VPG*_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG*_VPG_GENERIC_PACKET_DATA`: generic packet data index and four data bytes.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and `VPG*_VPG_GSP_IMMEDIATE_UPDATE_CTRL`: per-generic-packet frame update, immediate update, and pending bits for generic packet slots 0-14.
- `VPG*_VPG_GENERIC_STATUS` and `VPG*_VPG_MEM_PWR`: packet lock status, conflict occurred/clear, and VPG generic-stream-packet memory light sleep/power state.
- `VPG*_VPG_ISRC1_2_ACCESS_CTRL`, `VPG*_VPG_ISRC1_2_DATA`, `VPG*_VPG_MPEG_INFO0`, and `VPG*_VPG_MPEG_INFO1`: ISRC data indexing/data bytes and MPEG infoframe checksum/metadata/update fields.

The DOUT I2C block provides shared display I2C/DDC controller fields:

- `DC_I2C_CONTROL`, `DC_I2C_ARBITRATION`, `DC_I2C_INTERRUPT_CONTROL`, and `DC_I2C_SW_STATUS`: transfer start/reset/DDC select/transaction count, SW/DMCU arbitration, abort controls, done interrupts/acks/masks for SW and DDC1-DDC6/DDCVGA, and SW transfer completion/error/NACK/request status.
- `DC_I2C_DDC1_HW_STATUS` through `DC_I2C_DDC6_HW_STATUS` plus `DC_I2C_DDCVGA_HW_STATUS`: per-DDC hardware status, done/request/urgent, and EDID detect status/valid-try/state fields.
- `DC_I2C_DDC1_SPEED` through `DC_I2C_DDC6_SPEED` plus `DC_I2C_DDCVGA_SPEED`: threshold, filter-disable-during-stall, start/stop timing, and prescale fields.
- `DC_I2C_DDC1_SETUP` through `DC_I2C_DDC6_SETUP` plus `DC_I2C_DDCVGA_SETUP`: data/clock drive, reset length, clock enable, EDID detect enable/mode, controller enable, intra-byte delay, intra-transaction delay, and time limit.
- `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3` and `DC_I2C_DATA`: transaction read/write, stop-on-NACK, start/stop, byte count, data byte, data read/write, data index, and index write fields.
- `DC_I2C_EDID_DETECT_CTRL` and `DC_I2C_READ_REQUEST_INTERRUPT`: EDID detect wait/try/reset control plus per-DDC read-request occurred/int/ack/mask fields and global ack-enable/interrupt-type fields.

The miscellaneous DIO and DCIO surfaces include:

- `DIO_DCN_STATUS`, `DIO_SCRATCH0` through `DIO_SCRATCH7`, and `DIO_STATUS`: DCN active status, full-width scratch registers, and DIO enable state.
- `DIO_DP_ALPM_WAKEUP_INTERRUPT_STATUS`: ALPM wakeup status bits for DIGA through DIGG.
- `DIO_MEM_PWR_STATUS`, `DIO_MEM_PWR_CTRL`, and `DIO_MEM_PWR_CTRL2`: I2C and DP link memory power state, light-sleep disable, and light-sleep force fields for DPA through DPG.
- `DIO_CLK_CNTL`, `DIO_POWER_MANAGEMENT_CNTL`, `DIO_STEREOSYNC_SEL`, `DIO_SOFT_RESET`, `DIO_HDMI_RXSTATUS_TIMER_CONTROL`, `DIO_PSP_INTERRUPT_STATUS`, and `DIO_PSP_INTERRUPT_CLEAR`: DIO test clock selection, display/ref/soc/sym/DP ref clock gate disables, HDCP clock gate disables, power-management reset/busy state, stereo sync routing, I2S/SPDIF soft resets, HDMI RX status timer fields, and PSP interrupt status/message/clear fields.
- `DIG0_STREAM_MAPPER_CONTROL` through `DIG6_STREAM_MAPPER_CONTROL`: stream-to-link target fields.
- `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, and `DC_REF_CLK_CNTL`: generic signal enable/select fields, DCIO test clock and gate disable, and genlock clock output selection.
- `UNIPHYA_LINK_CNTL`, `UNIPHYA_CHANNEL_XBAR_CNTL`, `UNIPHYB_LINK_CNTL`, and the first visible field of `UNIPHYB_CHANNEL_XBAR_CNTL`: channel inversion, channel crossbar source, and DOUT PHY channel enable fields for UNIPHY A, with UNIPHY B continuing beyond the chunk.

## Control Flow

There is no executable control flow in this chunk. Compile-time consumers use these macros with matching register offsets and AMD display register helper macros to build register read/modify/write operations, field extraction, polling loops, interrupt handling, and hardware setup sequences.

The field names imply hardware workflows implemented elsewhere:

- AFMT users program HDMI/DP audio packets, audio infoframes, IEC 60958 channel status, CRC/test-ramp behavior, audio sample sending, FIFO overflow acknowledgement, and audio-enable-change acknowledgement.
- DME/VPG users select metadata requestors, enable metadata engines, coordinate double-buffered metadata updates, clear missed transmissions, write generic/ISRC/MPEG packet payload bytes, trigger frame or immediate updates, and monitor pending/conflict status.
- I2C/DDC users arbitrate ownership, program DDC speed/setup timing, enqueue up to four transactions, transfer data through indexed data registers, poll or service done/read-request interrupts, handle NACK/timeout/abort/overflow states, and use EDID detect controls.
- DIO/DCIO users inspect DCN activity, manage scratch state, respond to DP ALPM wakeups, gate clocks, control memory light sleep, reset audio subblocks, route streams to links, select stereo/genlock signals, and configure UNIPHY channel polarity/crossbar mapping.

Actual ordering requirements, locks, delays, polling conditions, access types, and error handling are not encoded in this header. They must come from the AMDGPU display implementation and the DCN 4.1.0 register specification.

## State And Invariants

The chunk defines state only as register bit positions and masks. Important visible state classes include:

- Audio formatter state: audio infoframe payloads, channel layout and enable fields, DP stream ID, HBR/60958 override bits, IEC 60958 channel status, audio CRC control/result, ramp generator settings, FIFO overflow, AZ audio/HBR enable, audio sample send/test/update controls, source selection, and AFMT memory power state.
- Metadata and video packet state: DME enable/requestor/stream/double-buffer/missed-transmission state and VPG generic packet data, update pending bits, packet conflict/lock status, ISRC data, MPEG info payload, and VPG memory power state.
- I2C/DDC state: controller start/reset and selected DDC line, arbitration ownership with SW and DMCU users, interrupt status/ack/masks, SW transfer errors, per-DDC hardware request/done/urgent status, EDID detect state, DDC bus timing/setup, transaction descriptors, data FIFO/index fields, and read-request interrupt state.
- DIO/DCIO state: DCN active flag, scratch registers, ALPM wakeup bits for DIGA-DIGG, I2C and DP memory power/light-sleep state, DIO and HDCP-related clock gating, power-management reset/busy bits, stereo sync selection, audio soft resets, HDMI RX status timer fields, PSP interrupt message/status, DIO enable, stream mapper targets, generic DC signal routing, genlock clock selection, and UNIPHY polarity/crossbar routing.

Repeated register families preserve a regular instance pattern: `AFMT0`-`AFMT3`, `DME0`-`DME3`, and `VPG0`-`VPG3` carry the same field layouts with only the instance prefix changed. The DDC setup/status/speed registers similarly repeat over DDC1-DDC6 and DDCVGA. Consumers should rely on the generated names and existing instance tables rather than infer physical connector order from the prefix alone.

## Dependencies

This fragment depends only on the C preprocessor and the surrounding include guard, but the constants are useful only with the rest of the DCN 4.1.0 register metadata.

Key external dependencies include:

- The matching DCN 4.1.0 offset/address header that defines register addresses for these shift/mask names.
- AMDGPU DC register helper macros and tables that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Display audio, HDMI/DP metadata, DME/VPG, DDC/I2C, stream-mapper, link-encoder, DCIO, and power-management implementation files that sequence these fields.
- Hardware register documentation or generator inputs for reset values, read/write permissions, write-one-to-clear behavior, field enumerations, and timing constraints.

## Risks And Edge Cases

- This generated-style data compiles even if a mask or shift is wrong. A single incorrect constant can update the wrong hardware bit, fail to acknowledge an interrupt/status bit, corrupt adjacent fields, or break display link/audio/DDC behavior.
- The range starts inside `DIG3_TMDS_CTL2_3_GEN_CNTL`; earlier shifts for lane 2 and lane 3 control fields are before line 37478, so this chunk alone is incomplete for that register.
- The range ends inside `UNIPHYB_CHANNEL_XBAR_CNTL`; only `UNIPHY_CHANNEL0_XBAR_SOURCE__SHIFT` is visible for that register, with the remaining shifts and all masks in the following chunk.
- Fields whose hardware name ends in `MASK` generate macro names like `..._MASK_MASK`, visible in I2C interrupt/read-request controls. String tooling must distinguish the field name from the generated mask suffix.
- Many names imply status, acknowledgement, clear, pending, or interrupt semantics, but the macro names do not encode whether a field is read-only, write-one-to-clear, self-clearing, double-buffered, or requires polling.
- Repeated AFMT/DME/VPG/DDC/DIG/UNIPHY instances create off-by-one and routing risks when mapping logical display instances to physical links, connectors, HPD/DDC lines, or PHY channels.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`; consumers should follow existing AMD helper conventions to avoid signedness-sensitive arithmetic or type promotion mistakes.
- I2C/DDC fields combine software, hardware, and DMCU arbitration/status in one generated surface. Correct use likely depends on ownership protocols and interrupt masking rules outside this header.

## Unresolved Cross-Chunk References

- Lines before 37478 contain the start of `DIG3_TMDS_CTL2_3_GEN_CNTL`, including field shifts not visible here.
- Lines after 39905 contain the rest of `UNIPHYB_CHANNEL_XBAR_CNTL`, then likely subsequent UNIPHY/DCIO fields needed to complete the DCIO routing surface.
- The empty address-block markers for `dcn_dcec_dio_dig3_hdcp2_hdcp2_dispdec`, `dcn_dcec_dio_hdcp_sha_dispdec`, `dcn_dcec_dio_hdcp1kp_dispdec`, and `dcn_dcec_dio_dio_dcperfmon_dc_perfmon_dispdec` expose no fields in this chunk; any relevant HDCP or perfmon definitions are outside this visible range or absent from this generated file section.
- Register offsets, reset values, enumerated field values, access permissions, and runtime sequencing are outside this `*_sh_mask.h` chunk and must be resolved from adjacent generated headers, register tables, and AMDGPU display code.
- Runtime consumers of these macros are not visible in the chunk. Behavior described here is inferred from generated register and field names plus AMD DC register-header conventions.


### chunk_c81003cf503a_0017 lines 39906-42419

# Chunk Research: chunk_c81003cf503a_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 39906-42419

## Scope And Role

This chunk is part of a generated AMD DCN 4.1.0 register shift/mask header. It exports C preprocessor constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` for register-field packing/unpacking in the AMD display driver. There are no functions, structs, runtime branches, or direct hardware accesses in this range; the runtime behavior is created by downstream code that includes this header and feeds these constants into register helper macros.

The chunk contains 2,096 `#define` entries. The visible groups cover late UNIPHY link/channel crossbar fields, DCIO chip GPIO/DDC/AUX/HPD/audio pad controls, UNIPHY reserved macro-control windows for instances 0-3, panel power sequencing and backlight PWM fields, DSCC0 display stream compressor fields, and the first field of DSCCIF0 configuration.

## Exported API Surface

The exported API is macro-only:

- `UNIPHYB_CHANNEL_XBAR_CNTL` partial fields at the chunk start, followed by complete `UNIPHYC` through `UNIPHYG` `LINK_CNTL` and `CHANNEL_XBAR_CNTL` shift/mask pairs. These define lane inversion, xbar source selection, and DOUT PHY channel enable bits.
- DCIO miscellaneous fields: `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, `CC_DC_MISC_STRAPS`, `DCIO_SPARE`, `INTERCEPT_STATE`, pattern generator controls, BL PWM frame-start display select, GSL/genlock/swaplock pad controls, debug output control, and `DCIO_SOFT_RESET`.
- Address block `dcn_dcec_dcio_dcio_chip_dispdec`: GPIO register fields for generic GPIOs, DDC1-DDC6 and DDCVGA pads, sync/genlock/swaplock, HPD1-HPD6, drive strength, TX impedance, RX enable, pull-up enable, AUX tuning/control, I2S/SPDIF audio pins, and AUX/I2C pad power-good status.
- Address blocks `dcn_dcec_dcio_dcio_uniphy{0,1,2,3}_dispdec`: repeated `DCIO_UNIPHYn_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, each exposing a full 32-bit `UNIPHY_MACRO_CNTL_RESERVED` field with shift `0x0` and mask `0xFFFFFFFFL`.
- Address block `dcn_dcec_pwrseq0_dispdec_pwrseq_dispdec`: panel/backlight power sequencing fields including GPIO enables, GPIO electrical controls, panel sequence control/state/delays/reference dividers, `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, group lock/update fields, debug selection, and spare bits.
- Address block `dcn_dcec_dsc0_dispdec_dscc_dispdec`: DSCC0 compressor controls, status, interrupt enable/status/clear fields, PPS config fields `DSCC0_DSCC_PPS_CONFIG0` through `CONFIG22`, memory power controls, squared/max error counters, output/rate buffer maximum fullness levels, and test/debug index/data fields.
- Address block `dcn_dcec_dsc0_dispdec_dsccif_dispdec`: starts `DSCCIF0_DSCCIF_CONFIG0` but only includes `INPUT_PIXEL_FORMAT__SHIFT` before the line range ends.

The macros are intended to be combined with companion register-offset macros from `dcn_4_1_0_offset.h` and register helper APIs such as `REG_SET`, `REG_GET`, `FD_MASK`, `FD_SHIFT`, and block-specific `*_SF` list macros.

## Control Flow

There is no local control flow. The only ordering is declarative:

- Register comments group a run of shift definitions followed by corresponding mask definitions.
- Address block comments mark hardware register namespaces.
- Repeated register families follow predictable instance ordering, for example DDC1-DDC6, AUX1-AUX6, UNIPHY0-UNIPHY3 reserved windows, and DSCC PPS config numbers.

Downstream control flow is indirect. For example, GPIO code includes this header and uses masks in `switch` cases to translate offsets and masks to logical GPIO IDs. DSC resource code initializes `dcn401_dsc_shift` and `dcn401_dsc_mask` tables by expanding `DSC_REG_LIST_SH_MASK_DCN401(__SHIFT)` and `DSC_REG_LIST_SH_MASK_DCN401(_MASK)`, whose fields correspond to DSCC macros in this chunk.

## State And Data Model

This chunk defines static constants only. It introduces no mutable state. The constants encode register field layout:

- `__SHIFT` values give least-significant bit positions.
- `_MASK` values give the full field bitmask, usually 32-bit `L` suffixed hexadecimal constants.
- Single-bit fields use one-bit masks; multi-bit fields use packed masks such as `0x000003FFL`, `0xFFFF0000L`, or `0xFC000000L`.
- Reserved UNIPHY macro-control fields are full-register fields, so any consumer must know the hardware meaning from outside this header.

State affected by consumers includes hardware GPIO pad configuration, DDC/AUX electrical setup, HPD detection, panel power sequencing, backlight PWM timing, DSCC compression PPS programming, interrupt status/clear handling, memory power controls, and debug bus selection.

## Dependencies And Consumers

Visible dependencies are textual and compile-time:

- Companion offset/base macros are required from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this header only supplies shifts and masks.
- AMD display register helper macros depend on exact macro names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c` includes this header and directly matches GPIO/DDC/HPD masks such as `DC_GPIO_DDC1_A__DC_GPIO_DDC1DATA_A_MASK` and `DC_GPIO_HPD_A__DC_GPIO_HPD1_A_MASK`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c` includes this header for HPD and DDC register construction; its DDC register tables include `phy_aux_cntl` and `dc_gpio_aux_ctrl_5` slots that align with AUX/DDC fields in this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` builds `dsc_shift` and `dsc_mask` using `DSC_REG_LIST_SH_MASK_DCN401`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.h` maps many `DSCC0_DSCC_*` fields in this chunk into `dcn401_dsc_shift`/`dcn401_dsc_mask`.

## Risks

- The chunk begins mid-register at `UNIPHYB_CHANNEL_XBAR_CNTL`: `UNIPHY_CHANNEL0_XBAR_SOURCE__SHIFT` is in the previous chunk, while the remaining shifts/masks are here. Any per-register summary or generator validation must merge across chunks.
- The chunk ends mid-register at `DSCCIF0_DSCCIF_CONFIG0`: only `INPUT_PIXEL_FORMAT__SHIFT` is present here; `BITS_PER_COMPONENT`, `DOUBLE_BUFFER_REG_UPDATE_PENDING`, and all masks continue in the next chunk.
- Generated register headers are brittle: a wrong mask, shift, suffix, or register-field spelling compiles into incorrect MMIO programming. There is no local type checking that a mask and shift belong to the same field.
- Several hardware families are repeated with near-identical bit layouts. Copy/paste or generation errors can be hard to spot, especially where available logical ports differ from the maximum hardware macro set. For example, the GPIO translation code currently comments out some DDC5 paths even though DDC5/DDC6 masks exist in this chunk.
- Full-register reserved macros expose `0xFFFFFFFFL` fields without semantic detail. Writes through these names would rely on external hardware documentation and may affect undocumented state.
- Interrupt status registers include both occurred and clear bits for DSCC output buffer overflow/underflow and end-of-frame-not-reached conditions. Consumers must preserve write-one-to-clear semantics if applicable; this header does not encode access policy.
- Panel power sequencing and backlight PWM fields control external display power timing. Incorrect shifts/masks can cause display bring-up, blanking, or power sequencing regressions that unit tests are unlikely to catch.

## Unresolved Cross-Chunk References

- Previous chunk must complete `UNIPHYB_CHANNEL_XBAR_CNTL` by providing `UNIPHY_CHANNEL0_XBAR_SOURCE__SHIFT` and likely the preceding `UNIPHYB_LINK_CNTL` group context.
- Earlier chunks likely define address-block headers and related UNIPHYA/UNIPHYB fields that establish the full UNIPHY macro pattern.
- Next chunk must complete `DSCCIF0_DSCCIF_CONFIG0` and then cover `DSC_TOP0_*` plus later DSCC/DSC instances. Without it, DSCCIF0's complete field/mask contract is incomplete.
- The whole-file merge should connect DSCC0 fields here with later DSCC1/DSCC2/DSCC3 equivalents, because downstream `dcn401_dsc` code allocates four DSC register instances.
- The whole-file merge should connect GPIO/DDC/AUX macros here with earlier or later offset definitions and the per-block register-list macros used by GPIO, HPD, DDC, and DSC components.


### chunk_ae7a9b53e82b_0018 lines 42420-44880

# Chunk Research: chunk_ae7a9b53e82b_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: `42420-44880`

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 register shift/mask header. It contains only C preprocessor constants; there are no functions, structs, branches, loops, or direct MMIO accesses in the requested range.

The slice starts inside `DSCCIF0_DSCCIF_CONFIG0`, then covers DSC top/control definitions, full visible DSC compressor/controller blocks for instances 1 through 3, DCOH top and PHY mux blocks, DP AUX instances 0 through 3, HPD0, and the beginning of HPD1. It ends mid-register at `HPD1_DC_HPD_INT_CONTROL`, before that register's masks and the rest of HPD1.

## APIs And Data Defined

- Public API is macro based. Hardware fields are exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,147 `#define` entries: 1,075 shift macros and 1,072 mask macros. The imbalance is caused by chunk boundaries: the first visible register is missing an earlier shift macro, and the last visible register contains only shifts.
- Register-comment grouping shows 25 address-block markers and 239 visible register comments.
- `DSCCIF0_DSCCIF_CONFIG0` tail: visible fields for DSC input pixel format, bits per component, and double-buffer update-pending state, but the `INPUT_PIXEL_FORMAT__SHIFT` is in the previous chunk.
- `DSC_TOP0` plus `DSC_TOP1` through `DSC_TOP3`: DSC clock enable/gating controls, debug enable/test clock selection, spare debug, and top test-debug index/data fields.
- `DSCC1`, `DSCC2`, and `DSCC3`: DSC compressor/controller fields for slice layout, rate-control buffer model size, output-buffer thresholds, double-buffer pending status, interrupt enables/status/clear bits, PPS configuration words 0 through 22, memory power controls, squared-error counters, max absolute error, output-buffer fullness, and rate-buffer model fullness.
- `DSCCIF1`, `DSCCIF2`, and `DSCCIF3`: input pixel format, bits per component, and update-pending fields for each DSC interface.
- `DCOH_TOP`: clock-control gates, clock enables, reference-clock selection, PHY wake gating, and spare register field.
- `PHY_MUX0` through `PHY_MUX3`: PHY mux enable, output selection, lane enable, PHY type, hotplug detect selection, AUX enable, and port type.
- `DP_AUX0` through `DP_AUX3`: AUX enable/reset/status, logical-service mode, HPD selection, arbitration, interrupt control, software and LS status/error flags, data/index windows, DPHY TX/RX timing controls, DPHY status, PHY wake control, and PHY wake status.
- `HPD0` and partial `HPD1`: hotplug detect status, sense bits, RX interrupt status, toggle filter timers, interrupt ACK/polarity/enable controls, HPD connection/RX timers, fast-train delay controls, and toggle filter delay controls. HPD1 is only visible through the shift macros for `HPD1_DC_HPD_INT_CONTROL`.

## Control Flow

There is no runtime control flow in this chunk. Runtime behavior is created by code that includes this header with the matching DCN 4.1.0 offset header and uses token-pasted register helper macros.

Typical downstream flow is:

1. A DCN401 source file includes `dcn_4_1_0_sh_mask.h` and the matching address/offset definitions.
2. Register-list macros such as `SR`, `SRI`, `SR_ARR_INIT`, `AUX_SF`, and `LE_SF` build tables of register addresses, shifts, and masks.
3. AMD Display Core helpers combine a register address with the generated shift/mask pair.
4. Runtime code performs read/modify/write, polling, status extraction, interrupt acknowledgement, or hardware initialization against MMIO registers.

Visible consumers in this tree include `dmub/src/dmub_dcn401.c`, `dc/resource/dcn401/dcn401_resource.c`, `dc/irq/dcn401/irq_service_dcn401.c`, `dc/gpio/dcn401/hw_translate_dcn401.c`, `dc/gpio/dcn401/hw_factory_dcn401.c`, `dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `dc/dio/dcn401/dcn401_dio_link_encoder.h`.

## State And Data Effects

- The chunk itself has no mutable C state and allocates no storage.
- Its constants define bit positions in 32-bit hardware registers. Consumers use the masks and shifts to extract or update hardware state.
- DSC-related fields affect display stream compression programming, including slice geometry, PPS payload configuration, rate-control thresholds, compressor interrupts, memory power state, and diagnostic counters.
- DP AUX fields affect sideband communication used for DisplayPort DPCD/I2C-over-AUX operations, link service reads, HPD association, arbitration, reset sequencing, interrupt status, electrical timing, and PHY wake handshakes.
- HPD fields affect display hotplug detection, RX interrupt handling, connection/disconnection filtering, and fast-training timing.
- Status and clear/ACK fields are semantically stateful even though this header only defines constants. Examples include `*_UPDATE_PENDING`, AUX done/error/timeout flags, AUX/PHY wake ACK bits, DSCC overflow/underflow clear fields, and HPD interrupt ACK fields.

## Dependencies

- The matching DCN 4.1.0 offset/address header is required to map these field masks to MMIO offsets; this file only supplies field positions.
- Downstream code depends on AMD Display Core register helper macros and token-pasting conventions. The generated names must exactly match register-table fields used by DCN401 resource, IRQ, GPIO, AUX, link encoder, clock manager, and DMUB code.
- The DSCC/DSCCIF/DSC_TOP instance prefixes must align with matching DSC register addresses in adjacent generated headers.
- DP AUX and HPD fields are shared conceptually with common DCE/DCN helper headers such as `dce_aux.h` and DCN link-encoder register lists, but the included ASIC-specific mask header must match the active hardware generation.
- Hardware behavior, legal values, reset values, and write-one-to-clear semantics are not encoded here; they are defined by hardware documentation and by the downstream display driver code that programs these registers.

## Risks And Invariants

- The core invariant is that each complete field normally has a matching `__SHIFT` and `_MASK` macro. This chunk is not a standalone complete API because it starts and ends inside register definitions.
- `_MASK` constants are raw register bit masks, not unshifted logical field widths. Consumers must shift logical values by `__SHIFT` and merge using `_MASK`.
- Instance prefixes encode hardware block identity. Mixing `DSCC1` masks with `DSCC2` addresses, `DP_AUX0` masks with `DP_AUX3` addresses, or `HPD0` masks with `HPD1` addresses can compile while programming the wrong register instance.
- Interrupt/status/clear fields require careful write semantics. A generic read-modify-write through a clear or ACK bit can accidentally drop status, fail to clear an interrupt, or acknowledge an event at the wrong time.
- Generated repeated blocks are highly parallel across instances 1-3 and AUX 0-3. Copy/paste or generator drift between instances would be hard to detect through compilation because symbol names remain valid.
- Some fields are reserved/spare or debug-only. Treating these as normal functional controls can make behavior ASIC-revision dependent.
- DP AUX electrical timing fields are narrow bitfields. Incorrect masks or shifts can affect AUX transaction reliability rather than causing an obvious compile-time failure.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DSCCIF0_DSCCIF_CONFIG0`, including at least `INPUT_PIXEL_FORMAT__SHIFT`, and likely the broader `DSCC0` block before it.
- The header guard, license, and earlier generated DCN 4.1.0 register families are outside this chunk.
- The following chunk completes `HPD1_DC_HPD_INT_CONTROL` masks and continues through the rest of HPD1 and later HPD instances.
- Companion offset definitions are outside this chunk and are required to verify that every visible register field has the intended `mm<REGISTER>` address and base index.
- Runtime semantics for DSC PPS fields, AUX transaction sequencing, HPD interrupt handling, and PHY wake handshakes are unresolved here; they require the downstream DCN401 driver paths and hardware specification.


### chunk_dbb82cdc53d4_0019 lines 44881-47321

# Chunk Research: chunk_dbb82cdc53d4_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`, lines 44881-47321.

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header fragment. It contains preprocessor constants only: every visible API is a `#define` naming either a bit-field shift (`...__SHIFT`) or bit mask (`..._MASK`) for a memory-mapped display register. There are no C functions, types, executable statements, or local algorithms in this line range.

The chunk starts inside the `HPD1_DC_HPD_INT_CONTROL` macro family and ends inside the `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` macro family, so both ends depend on adjacent chunks for complete register coverage.

## APIs And Register Surfaces

The exported API surface is the macro namespace consumed by AMD display code through register helper macros such as field extraction, field update, and register programming tables elsewhere in the driver. The key groups visible here are:

- HPD hot-plug-detect registers for HPD1 tail fields plus complete HPD2 and HPD3 blocks. These define interrupt status/control, sense bits, delayed sense, RX interrupt flags, connection and RX timers, enable bits, fast-train delays/enables, and connect/disconnect toggle-filter delays.
- HPO top-level control registers. `HPO_TOP_CLOCK_CONTROL` exposes clock-gating disable fields for display, SOC, HDMI stream/character, DP stream, and 32-symbol clocks plus a test clock select field; `HPO_TOP_HW_CONTROL` exposes `HPO_IO_EN`.
- DP stream mapper controls `DP_STREAM_MAPPER_CONTROL0` through `CONTROL5`, each mapping a stream to a link target through a 3-bit `DP_STREAM_LINK_TARGET` field.
- HDMI link, FRL, stream, audio-format, transport block, and metadata packet registers for encoder instance 0. These include enable/reset/clock controls, FRL lane/training/scrambler/meter/memory fields, stream clock/input mux/FIFO status fields, AFMT audio info/ACP/60958/CRC/status/memory controls, VPG4 generic packet registers, DME4 metadata engine controls, and HDMI TB generic packet, ACR, CRC, mode, timing, metadata, FIFO, and memory controls.
- DP stream encoder instance 0 registers. These include stream clock gating, input mux, audio enable, ramp-adjuster FIFO status, APG0 audio packet generator controls, DME5 metadata controls, VPG5 generic packet controls, and DP SYM32 encoder 0 controls.
- DP SYM32 encoder 0 registers. These cover enable/dual-pixel control, video FIFO and double-buffering, pixel format, MSA fields, hblank, generic secondary-data packet controls 0-14, SDP audio/metadata/framing/ATP controls, idle pattern, VBID and stream controls, panel replay, CRC, symbol count, ALPM sleep/wake/request/ready/hardware/status/start/interrupt controls, memory power, and spare fields.
- DP stream encoder instance 1 begins here with the same stream encoder, APG1, DME6, and VPG6 pattern as instance 0. The VPG6 block is incomplete at the end of the chunk.

## Control Flow

There is no runtime control flow in this chunk. Control flow is implicit in downstream register programming sequences:

- Drivers configure link/stream blocks by combining a field value shifted by `...__SHIFT` with its corresponding `..._MASK`.
- Status paths read registers and isolate fields with the masks, especially HPD status, FIFO status, CRC result/status, APG/VPG/DME status, symbol counts, and ALPM wake/status fields.
- Interrupt/status clear paths likely write clear or ack fields such as HPD interrupt ack bits, DME metadata taken/missed clear bits, APG audio CRC done clear, FIFO overflow clear, HDMI/DP CRC controls, and ALPM wake interrupt ack fields.
- Double-buffer and frame-update controls indicate synchronization points where users of these macros must coordinate packet/video updates with hardware frame timing.

## State Modeled

The macros describe hardware state rather than software-owned state:

- Hot-plug state: connection sense, delayed sense, interrupt status, RX interrupt status, polarity, enable, ack, and debounce/filter timers.
- Clock and power state: HPO clock gates, HDMI/FRL/link clocks, per-block memory power force/disable/state/default-low-power fields for FRL, AFMT, VPG, DME, APG, HDMI TB, and DP SYM32.
- Link and stream routing state: DP stream-to-link mapper target fields, HDMI stream input mux, DP stream encoder input mux, and stream/audio enables.
- Packet/audio metadata state: generic packet access/data, frame and immediate update bits, ACP/audio info/60958 channel status fields, ACR fields, VBI/GC/MPEG/ISRC metadata, APG debug packet/audio controls, and DME metadata double-buffer status/disable fields.
- Video transport state: DP SYM32 video format/MSA/VBID/stream/panel replay/CRC/idle pattern/SDP controls and HDMI TB pixel format, packet, active/blank timing, and CRC fields.
- Low-power state: DP SYM32 ALPM sleep/wake/request/ready/hardware-mode/status/start/wake-interrupt fields.

## Dependencies

This header fragment depends on the matching address header for register offsets; this file provides only field layout. Correct use requires the corresponding `dcn_4_1_0_offset.h` definitions and the AMD display register access helpers that bind register names, masks, and shifts into read/write operations.

The macro names encode hardware instance numbers and must line up with other generated tables. For example, APG0/DME5/VPG5 pair with DP stream encoder 0, APG1/DME6/VPG6 pair with DP stream encoder 1, and AFMT4/DME4/VPG4 pair with HDMI stream encoder 0 in this generated namespace. Any consumer using instance-indexed tables must preserve those relationships.

## Risks

- Because this is generated register metadata, manual edits are high risk. A wrong shift or mask silently corrupts hardware programming and can affect display link bring-up, audio packets, metadata delivery, interrupts, CRC diagnostics, or low-power behavior.
- The chunk contains many repeated register families with near-identical fields across instances. Copy/paste or generation drift is hard to notice without comparing against the hardware source of truth and adjacent instance blocks.
- Several fields are status-clear or ack style bits. Downstream code must know whether a bit is write-one-to-clear, read-only, or latch/enable; the names imply behavior but this header does not encode access semantics.
- The line range starts and ends mid-family, so a merged report must avoid treating the HPD1 and VPG6 coverage here as complete.
- Numeric masks are 32-bit constants with `L` suffixes. Consumers must avoid signed-width assumptions when composing values, especially for high-bit masks such as `0x80000000L` and `0xFF000000L`.

## Unresolved Cross-Chunk References

- The beginning of `HPD1_DC_HPD_INT_CONTROL` is outside this chunk. Its earlier shift fields and the enclosing address-block comment should be resolved from the previous chunk.
- `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` continues after line 47321. The masks for visible frame-update fields and later VPG6 registers are unresolved here.
- Address definitions, register offsets, enum-like field meanings, reset defaults, access permissions, and programming order are not present in this mask header fragment and must be researched in neighboring generated headers, AMD display code, or hardware documentation.
- Consumers of these macros are not visible in this chunk. Cross-file research is needed to identify which display paths program HPD, HDMI FRL/TB, DP stream encoder, DP SYM32, APG, DME, and VPG registers for DCN 4.1.0.


### chunk_b3a1d3871434_0020 lines 47322-49716

# Chunk Research: chunk_b3a1d3871434_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 47322-49716

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 register shift/mask header. It contains 2,137 preprocessor `#define` constants: 1,063 `__SHIFT` macros and 1,074 `_MASK` macros. There are no C functions, structs, enums, declarations, or executable statements in this range.

The range starts inside `VPG6_VPG_GSP_FRAME_UPDATE_CTRL`, after the first frame-update shift fields for generic packets 0-12. It then covers the end of the VPG6 block, complete HPO DP stream/audio/metadata/VPG/symbol-encoder field blocks for stream instances 2 and much of 3, and a complete `DP_SYM32_ENC1` and `DP_SYM32_ENC2` symbol-encoder field set. The range ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`; its last two masks and later GSP controls are outside this chunk.

## APIs And Data Defined

- The public API surface is generated preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define a bitfield's least-significant bit. `_MASK` constants define the already-positioned mask consumed by AMD display register helpers.
- This file provides field positions and masks only. It must be paired with the matching offset header `dcn_4_1_0_offset.h` to form complete MMIO register access metadata.
- Visible address blocks include `dcn_dcec_hpo_dp_stream_enc1_vpg_vpg_dispdec`, `dcn_dcec_hpo_dp_sym32_enc1_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_apg_apg_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_dme_dme_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_vpg_vpg_dispdec`, `dcn_dcec_hpo_dp_sym32_enc2_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_apg_apg_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_dme_dme_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_vpg_vpg_dispdec`, and the beginning of `dcn_dcec_hpo_dp_sym32_enc3_dispdec`.

Major visible register families:

- `VPG6`, `VPG7`, and `VPG8` define generic packet access/data byte fields, GSP frame-update and immediate-update bits for generic packets 0-14, pending bits, generic lock/conflict status, VPG memory-power control, ISRC 1/2 indexed data fields, and MPEG info packet byte/update fields.
- `DP_STREAM_ENC2` and `DP_STREAM_ENC3` define stream encoder clock enable/status/gating fields, input mux selection, audio stream enable, clock-ramp adjuster FIFO controls/status, and spare register fields.
- `APG2` and `APG3` define audio packet generator reset/enable and debug controls, packet source selection, ACP/audio info bytes, IEC 60958 debug fields, audio CRC control/result fields, debug ramp controls, audio/HBR/FIFO status, DTO debug counters, memory power, and spare fields.
- `DME7` and `DME8` define metadata engine control fields: HUBP requestor ID, enable, stream type, double-buffer pending/taken/clear/disable state, missed-transmission flags, and DME memory-power controls.
- `DP_SYM32_ENC1` and `DP_SYM32_ENC2` provide complete visible HPO DP 32-symbol encoder field sets: encoder enable/reset/status, pixel-to-symbol FIFO control/status, MSA and pixel-format double buffering, pixel encoding/component depth, MSA payload words 0-8, HBLANK minimum symbol width, GSP SDP controls 0-14, SDP/audio/metadata controls, framing and ATP controls, idle pattern selection, MSA/VBID/stream/panel replay controls, video CRC, symbol count, ALPM sleep/wake/ready/status/interrupt controls, memory power, and spare fields.
- `DP_SYM32_ENC3` begins the same symbol-encoder pattern through MSA fields, HBLANK, and GSP SDP controls 0-4, but is incomplete at this chunk boundary.

## Control Flow

There is no runtime control flow in the header itself. The constants affect control flow indirectly through generated register tables and MMIO helper paths:

1. DCN 4.1.0 display code includes `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Resource code builds register, shift, and mask tables with token-pasting macros such as `DCN31_VPG_MASK_SH_LIST(__SHIFT)`, `DCN31_APG_MASK_SH_LIST(_MASK)`, and `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST(...)`.
3. Runtime objects for stream encoders, VPGs, APGs, DMEs, and HPO DP symbol encoders select the instance-specific register table.
4. AMD display helpers then use the offset, shift, and mask metadata to compose writes, preserve unrelated register bits, and extract status fields.

Any wrong field value here therefore changes behavior only when consumer code reads, writes, or updates the corresponding hardware register.

## State And Data Effects

- The chunk itself has no mutable program state and performs no hardware access.
- Consuming code uses these constants to program HPO DisplayPort stream state, audio packet generation, metadata transmission, VPG generic sideband packets, symbol encoder video framing, CRC collection, panel replay controls, ALPM link-power behavior, and memory low-power states.
- Many fields represent hardware state or pending status rather than simple configuration: reset-done bits, FIFO overflow/underflow status, double-buffer pending/taken flags, trigger transmission pending/deadline-missed flags, audio CRC result bits, generic packet conflict status, ALPM wake interrupts, and memory power state.
- Several fields are clear-style controls in the same registers as status fields, including VPG conflict clear, APG FIFO overflow clear, DME metadata double-buffer/missed-transmission clear bits, CRC clear controls, and ALPM interrupt clear. Register-update callers must preserve unrelated fields and respect write-one or hardware-clear behavior.
- Repeated instance blocks are intended to be structurally similar. Correctness depends on `VPG6/7/8`, `APG2/3`, `DME7/8`, `DP_STREAM_ENC2/3`, and `DP_SYM32_ENC1/2/3` being bound to the matching hardware instances by resource construction.

## Dependencies

- Direct includers visible in this repository are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk cannot provide register addresses by itself.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` assembles relevant mask/shift tables using existing VPG, APG, and HPO DP stream encoder mask-list macros.
- The common consumer APIs are the AMD display register helper macro families, including `REG_GET`, `REG_SET`, `REG_UPDATE`, multi-field update helpers, and register-table constructors that paste register and field names into generated macro names.
- Field semantics depend on DC display modules outside this chunk, especially VPG/APG/DME handling, HPO DP stream encoder setup, metadata packet handling, audio packet generation, CRC paths, panel replay, and ALPM code.
- The authoritative generator input or ASIC register database is not visible here; this header is a generated hardware ABI contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-bit error in a shift or mask can compile cleanly while causing later MMIO updates to touch the wrong hardware field.
- Shift/mask pairs must remain aligned by exact register and field spelling. Token-pasting consumers rely on names like `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL10__GSP_PAYLOAD_SIZE_MASK` existing exactly.
- The chunk starts and ends inside field groups. Local pair-count or completeness checks will report false mismatches for `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` and `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4` unless adjacent chunks are considered.
- Repeated instance families are high risk for generation drift. A value copied from `DP_SYM32_ENC1` to `DP_SYM32_ENC2` may look plausible, but the prefix and table binding still determine the targeted hardware instance.
- Wide masks such as `0xFFFFFFFFL`, byte-lane masks, and repeated GSP control masks are intentional field layouts, not necessarily suspicious duplicates.
- Status, pending, and clear bits share several registers. Incorrect masks can leave pending state uncleared, accidentally clear status, or update configuration while a double buffer is pending.
- Several names encode hardware spelling as generated, including `VPG_GENERIC_CONFLICT_OCCURED`; consumers may rely on that exact misspelling.
- Manual edits are risky because this file has no type checking or local semantic validation beyond preprocessor macro expansion.

## Unresolved Cross-Chunk References

- Lines before 47322 contain the beginning of the `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` field list, plus earlier stream-encoder/APG/DME/VPG content for preceding instances.
- Lines after 49716 contain the remaining masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`, GSP controls 5-14, and the rest of the instance-3 symbol-encoder field groups.
- This chunk cannot verify that every field macro has a matching register offset macro in `dcn_4_1_0_offset.h`; that requires cross-file generated-header analysis.
- Legal field encodings, reset values, access modes, and write-one-clear behavior are not represented in the macro names and require the ASIC register specification or the generator inputs.
- Runtime call paths that decide when to program these fields are outside the chunk, mainly in DCN401 resource construction, HPO DP stream encoder, VPG, APG, DME, audio, metadata, CRC, panel replay, and ALPM implementation code.


### chunk_e90efdc93497_0021 lines 49717-52203

# Chunk Research: chunk_e90efdc93497_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 49717-52203

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register-field bit shifts and masks, plus generated comments for register and address-block boundaries. There are no C functions, structs, enums, runtime branches, storage objects, or direct MMIO accesses in this range.

The visible API surface is the generated macro namespace consumed by AMDGPU display code through token-pasted register helpers. The range contains 2,095 `#define` lines. It starts inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`, after most of that register's fields have already appeared, and ends inside `RDPCSTX1_RDPCSTX_PHY_CNTL1`, before that register's final mask.

## APIs And Register Blocks

### DP_SYM32_ENC3 tail

Lines 49717-50137 finish the HPO DP symbol32 encoder instance 3 mask/shift definitions.

- The chunk begins with the final visible masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL5` through `CONTROL14` define identical GSP packet-control fields: video and idle continuous transmission enables, one-shot trigger controls, trigger position, double-buffer enable and pending state, payload size, SOF reference, deadline-missed and transmission-pending status, and a 16-bit transmission line number.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_CONTROL` exposes stream-level SDP enable, GSP0 priority, and CRC16 enable bits.
- Audio and metadata controls include `SDP_AUDIO_CONTROL0/1`, `SDP_METADATA_PACKET_CONTROL`, `SDP_FRAMING`, `SDP_ATP_CONTROL0/1`, and audio mute/status, ASP/ATP/AIP/ACM/ISRC enables, ATP frequency override, metadata double buffering, and line-number scheduling.
- Video-related controls include idle pattern, MSA transmission, VBID compressed-stream flag scheduling, video stream enable/status, panel replay tunneling optimization, CRC control/results/status, and BS symbol-count control/status.
- ALPM controls include sleep/wake line scheduling, request offsets, SDP pending mode, hardware-mode state, current frame/status, start state, wake interrupt scheduling/status, and memory power control.
- The block ends with a full-width `DP_SYM32_ENC_SPARE` field.

### HPO DP link and DPHY instances

Lines 50138-51315 cover four repeated HPO DP link encoder and symbol32 DPHY instance groups.

- `DP_LINK_ENC0` through `DP_LINK_ENC3` each provide link encoder clock enable/on status and a full-width spare field.
- `DP_DPHY_SYM320` through `DP_DPHY_SYM323` each define the same DPHY register shape for instance-specific link PHY programming.
- DPHY control/status fields include enable, reset, precoder enable, mode, lane count, output mode, short TPS2 behavior, start-from-sleep, current mode, rate/SAT update pending status, scheduler status, and CM-mode enable.
- Encryption and scheduling fields include LVP encrypt enable/disable values, SAT update control, six virtual-channel rate controls, six SAT VC slot/source controls, and matching SAT VC status registers.
- eDP and ALPM fields cover eDP mode/security strength, ASSR seeds, ALPM sleep pattern timing, wake lock/LFPS/CDS timing, and minimum sleep-cycle controls.
- Test-pattern support includes per-lane test-pattern and PRBS selections, four PRBS seeds, SQ pulse width, and eleven custom 24-bit pattern registers.
- Error/status fields expose total slot count, rate, duplicate VC stream source, missing ACT, unexpected mode transition, illegal stream symbol, rate counter saturation, counter overflow, cipher error, and early ALPM wake request.
- Symbol counting fields expose LLCP and cycle counters with enable/reset controls.

The HDCP2 address-block comments for link encoder instances 0-3 appear, but this specific chunk does not define HDCP2 fields under those comments.

### DLPC and DPCSSYS CR windows

Lines 51318-51398 cover the DLPC block and four DPCSSYS CR address/data windows.

- `DLPC_ENABLE` defines enable, trigger enable, trigger clear, and trigger status bits for power-up, OTG resync, and DCN ZSC LONO power-up events.
- `DLPC_CURRENT_COUNT`, `DLPC_OPTC_SNAPSHOT`, `DLPC_PWRUP`, `DLPC_OTG_RESYNC`, `DLPC_DCN_ZSC_LONO_PWRUP`, `DLPC_SPARE`, and `DLPC_COUNTER_INIT_VALUE` are full-width value or spare fields.
- `DPCSSYS_CR0` through `DPCSSYS_CR3` each define 16-bit `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA` fields, forming repeated control-register address/data apertures.

### RDPCSTX0 complete visible block

Lines 51399-51984 cover a full visible `dcn_dpcssys_dpcs0_rdpcstx0_dispdec` register-field block.

- `RDPCSTX0_RDPCSTX_CNTL` controls CBUS/SRAM/TX soft resets, CM mode override, lane bit-order reversal, interrupt masking, PLL update request/pending state, request/ack handshaking, per-lane FIFO enables, per-lane MSB packing, FIFO read-start delay/start/enable, VCM packing, and TX soft reset.
- Clock and interrupt registers expose per-lane TX clock enables, clock-on status, PHY reference alternate clock, SRAM/OCLA clock gates and enables, antiglitched config clock gate, FIFO overflow/toggle/error status, clear bits, interrupt masks, and FIFO-disabled status.
- PLL, CR, SRAM, scratch, spare, and conversion registers expose PLL update data, CR address/data, memory power snapshot/disable/force/state, scratch/spare words, CR convert FIFO empty/full state, and PHY encoder type select.
- Pattern, timing, and PHY controls include DPALT spare, pattern detect lane/error control, beacon/data-enable delay programming, PHY reset/APB/test powerdown/ref range/rtune/clock-detect/SRAM status, PHY power-gating and stable status, loopback and test reference clock bits, per-lane TX reset/disable/clock/data/request/ack controls, DPALT disable/4-lane controls, PLL/MPLLB/SSC/divider/calibration settings, drive boost controls, fuse-derived EQ and analog trim fields, RX lock values, scratch registers, generic PHY in/out buses, byte-order changes, and PLL update address/data override registers.

### RDPCSTX1 partial block

Lines 51985-52203 begin `dcn_dpcssys_dpcs0_rdpcstx1_dispdec`. The visible portion mirrors the start of `RDPCSTX0`.

- The chunk includes `RDPCSTX1_RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, `RDPCS_TX_PLL_UPDATE_DATA`, `RDPCS_TX_CR_ADDR`, `RDPCS_TX_CR_DATA`, `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_SCRATCH0`, `RDPCSTX_SPARE`, `RDPCSTX_CNTL2`, `RDPCSTX_DPALT_CNTL_SPARE`, `RDPCSTX_PATTERN_DETECT_CTRL`, `RDPCSTX_CNTL4`, `RDPCSTX_PHY_CNTL0`, and most of `RDPCSTX_PHY_CNTL1`.
- `RDPCSTX1_RDPCSTX_PHY_CNTL1__RDPCS_PHY_ANA_PWR_STABLE_MASK` is immediately after the requested range, so the `PHY_CNTL1` field set is incomplete in this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by source files that include this generated header, pair these `*_SHIFT` and `*_MASK` macros with matching DCN 4.1.0 register offsets, and use AMD display register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and per-block field-list macros.

The hardware flows represented by the field names include:

- SDP/GSP packet scheduling on HPO DP encoder 3: enable packets, select continuous or one-shot transmission, choose payload sizes, schedule by SOF and line number, and observe pending/deadline-missed/double-buffer status.
- DP stream and low-power sequencing: video stream enable/disable, MSA/VBID scheduling, CRC capture, symbol counting, ALPM sleep/wake requests, ALPM hardware mode, wake interrupts, and encoder memory power.
- HPO DPHY setup: enable/reset DPHY instances, configure mode/lane count/output mode, update virtual-channel rates and SAT slots, configure eDP ASSR/security, program ALPM timing, select test patterns, inspect errors, and count LLCP/cycles.
- RDPCS/RDPCSTX PHY sequencing: reset and clock domains, program FIFO and lane packing, request PLL updates, clear/mask FIFO and DPALT interrupts, program PHY power/reset/loopback/PLL/drive/fuse fields, and inspect ready/stable/status bits.
- DLPC trigger handling: enable counters/triggers, clear trigger status, and read full-width event snapshots.

Ordering constraints, polling loops, write-one-to-clear semantics, self-clearing bits, and side effects are not encoded here; they must come from the consuming driver logic and hardware specification.

## State

This chunk defines immutable compile-time constants. The runtime state represented by those constants includes:

- Configuration state: DP SDP/GSP enables, packet priority, packet line scheduling, audio/metadata/ATP options, video stream and panel replay controls, ALPM scheduling, link encoder clock enables, DPHY mode/lane/output configuration, VC rates/SAT slot allocation, eDP/ASSR parameters, RDPCS reset/clock/FIFO/lane packing/PLL/PHY controls, and DLPC trigger enables.
- Live status state: GSP pending/deadline/double-buffer bits, audio mute status, video stream status, CRC valid/result fields, symbol counts, ALPM current state/frame, DPHY current mode/update pending/scheduler status/errors, RDPCS PLL update pending, clock-on status, FIFO errors/disabled state, PHY stable/ack/clock-detect/SRAM status, and DLPC trigger status.
- Interrupt and clear state: ALPM wake interrupt occurrence/clear, RDPCSTX FIFO/DPALT/register error clear and mask fields, and DLPC trigger clear bits.
- Data/value windows: ATP frequency, CRC results, DPHY VC rates and SAT slots, ASSR and PRBS seeds, test-pattern custom values, DLPC counters/snapshots, CR address/data apertures, scratch/spare words, fuse trims, generic PHY buses, byte-order tables, and PLL override data.

The macros are untyped integer constants, so consumers must pair each field with the correct register instance and must preserve unsigned 32-bit register semantics.

## Dependencies

- Depends on the matching DCN 4.1.0 register offset header for register addresses and base indices.
- Depends on AMDGPU display register helper conventions that token-paste register names and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Depends on DCN 4.1.0 HPO DP encoder, DPHY, DLPC, DPCSSYS, and RDPCS/RDPCSTX driver code to impose sequencing, polling, reset, interrupt, and power-management semantics.
- Depends on the generated ASIC register database. The repeated instance patterns (`DP_DPHY_SYM320-323`, `DP_LINK_ENC0-3`, `DPCSSYS_CR0-3`, `RDPCSTX0/1`) should be regenerated from the authoritative hardware source rather than edited manually.
- Depends on adjacent chunks for complete boundary registers: the start of `GSP_CONTROL4` is before this range, and the end of `RDPCSTX1_RDPCSTX_PHY_CNTL1` plus the rest of `RDPCSTX1` follow this range.

## Risks And Invariants

- Boundary incompleteness is material. This chunk starts with only two masks from `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4` and ends before the final `RDPCSTX1_RDPCSTX_PHY_CNTL1` mask, so chunk-local completeness checks will produce false positives unless neighboring chunks are considered.
- Repeated generated blocks create copy/generation risk. `DP_DPHY_SYM320-323` and the visible `RDPCSTX0/1` groups are structurally similar; a single wrong instance prefix or mask value can compile while targeting the wrong link or lane.
- Field names that already contain `MASK` generate symbols ending in `_MASK_MASK`, especially interrupt-mask fields. Consumers and analysis scripts must distinguish the generated suffix from the hardware field name.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require unsigned 32-bit treatment. Signed intermediate arithmetic or ad hoc bit extraction can mis-handle these fields.
- Clear, reset, request, trigger, and update bits likely have side effects that are invisible in this header. Incorrect write ordering can cause stuck pending bits, missed interrupts, broken link training, or PHY/PLL instability.
- Packet and ALPM timing fields are line/frame sensitive. Incorrect GSP, metadata, MSA/VBID, sleep/wake, or wake-interrupt values may fail intermittently rather than producing deterministic compile-time or boot-time errors.
- RDPCS PHY fields affect analog and link behavior, including PLL, boost, fuse, power, reset, and lane controls. Manual changes can produce display link failures that are hard to isolate.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier fields of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`, including its shift definitions and most masks.
- The following chunk contains `RDPCSTX1_RDPCSTX_PHY_CNTL1__RDPCS_PHY_ANA_PWR_STABLE_MASK` and the rest of the `RDPCSTX1` PHY, fuse, scratch, byte-order, and PLL override definitions.
- Earlier `DP_SYM32_ENC3` SDP payload/control definitions before `GSP_CONTROL4`, and later DP symbol32 encoder instances or other display blocks, are outside this requested range.
- Exact users of these macros, register offsets, access helper tables, hardware sequencing, and ASIC-generation compatibility rules must be resolved in the corresponding DCN 4.1.0 AMDGPU display source files and the matching offset/default headers.


### chunk_d131c6499904_0022 lines 52204-54618

# Chunk Research: chunk_d131c6499904_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 52204-54618

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header. It defines preprocessor constants for hardware register bit fields: every visible API is a `#define` ending in either `__SHIFT` or `_MASK`. There are no functions, structs, enums, global variables, conditionals, or executable statements in this range.

The range contains 2,118 `#define` lines, 17 visible `addressBlock` markers, and 246 register comment markers. It starts with the final mask of `RDPCSTX1_RDPCSTX_PHY_CNTL1`, covers the remainder of the RDPCSTX1 PHY/control field definitions, complete RDPCSTX2 and RDPCSTX3 field blocks, the first HDA/Azalia controller and stream-descriptor blocks, and ends after the shift macro for `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`.

## APIs And Data Defined

The API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field in a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families visible in this chunk:

- `RDPCSTX1` tail: the final `PHY_CNTL1` analog-power-stable mask, then `PHY_CNTL2` through `PHY_CNTL17`, fuse registers, load-value registers, scratch registers, `RDPCS_CNTL3`, and PLL update override fields.
- Complete `RDPCSTX2` and `RDPCSTX3` blocks under `dcn_dpcssys_dpcs0_rdpcstx2_dispdec` and `dcn_dpcssys_dpcs0_rdpcstx3_dispdec`. Each instance exposes display PHY/PCS control fields for transmitter enables, clocks, resets, interrupts, SRAM controls, AUX/DPALT control, lane training state, PLL update data, CR address/data access, scratch/spare registers, fuses, and PHY tuning fields.
- Host HDA/Azalia `AZCONTROLLER0` block: CORB/RIRB base addresses, read/write pointers, DMA enables, memory-error and response interrupts, immediate command/response interfaces, DMA position buffer address fields, and wall-clock alias fields.
- HDA endpoint/root/input endpoint 0 immediate-command data/index fields.
- HDA output stream descriptor blocks `AZSTREAM0_0` through `AZSTREAM7_0`. Each stream has control/status, link-position, cyclic-buffer length, last-valid index, FIFO size, format, BDL pointer lower/upper address, and link-position alias fields.
- HDA controller-global block under `dcn_dcec_hda_azcontroller_azdec`: global capabilities/version/payload registers, global control/status, wake/state-change status, interrupt enable/status for streams 0-15 plus controller/global bits, wall clock, stream synchronization, controller-1 CORB/RIRB/immediate-command/DMA-position fields, and the start of endpoint/input-endpoint 1 definitions.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor content is a flat sequence of macro definitions with no `#if`, `#ifdef`, macro functions, or include-time branching inside the requested range.

The only meaningful order is the generated register-map order:

1. Finish the in-progress `RDPCSTX1_RDPCSTX_PHY_CNTL1` register.
2. Continue through the remaining `RDPCSTX1` RDPCS/RDPCSTX PHY and PLL-related registers.
3. Define complete replicated `RDPCSTX2` and `RDPCSTX3` register-field blocks.
4. Define HDA/Azalia controller 0, endpoint/root/input endpoint 0, and output stream 0-7 descriptor fields.
5. Define HDA controller-global fields and begin the controller-1 endpoint/input-endpoint area.

Runtime sequencing, polling, interrupt handling, and register access decisions are implemented by consumers of these macros, not by this header slice.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, mutate driver state, acquire locks, or emit code.

The constants indirectly affect hardware state when included by AMDGPU DCN code and passed to register helper macros. In particular:

- RDPCSTX fields describe state/control bits for DP PHY lanes 0-3, including reset, disable, clock-ready, data-enable, request/ack handshakes, loopback, polarity inversion, term control, rate/width, power state, MPLL enable, DPALT disable/ack, PLL fractional settings, fuses, load values, and SRAM/CR access.
- HDA controller fields describe DMA ring state for CORB/RIRB, immediate codec command issue/response status, wall-clock and DMA position buffers, stream descriptor run/reset/interrupt/status fields, and audio format fields.
- Interrupt enable/status and status-like fields can map to hardware behaviors such as read-only status, clear-on-write, or write-one-to-clear, but those semantics are not encoded in the macro names alone.

## Dependencies

Visible and inferred dependencies:

- The matching offset header `dcn_4_1_0_offset.h` is needed to pair these field definitions with actual MMIO register offsets.
- AMDGPU display register helpers depend on the `__SHIFT` and `_MASK` naming convention to build field updates, extracts, and read-modify-write operations.
- RDPCSTX definitions depend on the DCN/DPCS hardware register contract for DisplayPort PHY/PCS programming and link bring-up.
- HDA/Azalia definitions depend on the HD Audio controller programming model for CORB/RIRB command rings, stream descriptors, immediate command interfaces, DMA position buffers, and interrupts.
- This generated header must remain synchronized with hardware register database generation and with consumer tables that select RDPCSTX and HDA instances.

## Risks And Invariants

- Boundary risk: line 52204 is only the final mask for `RDPCSTX1_RDPCSTX_PHY_CNTL1`; the matching comment, all `__SHIFT` macros, and the preceding masks for that register are before this chunk.
- Boundary risk: line 54618 defines only the `__SHIFT` macro for `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`; its `_MASK` and the following input-endpoint/root/stream-1 definitions are after this chunk.
- Each field is expected to have a matching `__SHIFT` and `_MASK`. The chunk boundaries intentionally break that invariant for at least the first and last visible registers.
- RDPCSTX1, RDPCSTX2, and RDPCSTX3 are highly repetitive. A single copied bit position or mask from the wrong instance or lane would be hard to spot in review and could program the wrong lane, power state, PLL field, interrupt bit, or fuse/load setting.
- Many masks cover multi-bit fields, such as rates, widths, PLL fractional numerator/denominator values, audio stream format fields, BDL address fields, and stream number fields. Consumers must shift and mask consistently or they can leak adjacent bits.
- HDA controller and stream-descriptor fields include DMA enable/control, ring pointers, interrupt status, and base address fields. Incorrect masks can corrupt command-ring operation, audio stream DMA, or interrupt handling.
- Global HDA interrupt masks expose stream 0-15 bits plus controller/global bits. Confusing per-stream descriptor interrupts with global interrupt aggregation can cause missed or stuck interrupts.
- The header uses global preprocessor names. Including incompatible ASIC-generation shift/mask headers in the same translation unit can create macro redefinition hazards or silently select fields for the wrong register layout.

## Unresolved Cross-Chunk References

- Earlier `RDPCSTX1` definitions, including the beginning of `RDPCSTX1_RDPCSTX_PHY_CNTL1` and prior `RDPCSTX1` control registers, are outside this chunk.
- Later `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA` mask, `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_INDEX`, `AZROOT1`, and subsequent HDA stream blocks are outside this chunk.
- File-level include guards, license/header metadata, earlier register families, later register families, and the final `#endif` are outside the requested range.
- Offset macros, base-index macros, register access helpers, and the actual call sites that read/write these fields are not visible here.
- Hardware semantics such as reset values, read/write permissions, side effects, clear-on-write behavior, required delays, and polling order require consumer code or hardware documentation beyond this macro-only slice.


### chunk_265ae6b6ca2f_0023 lines 54619-57464

# Chunk Research: chunk_265ae6b6ca2f_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 54619-57464

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask header. It defines C preprocessor constants for bitfield shifts and masks, using the generated naming pattern:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The range contains 2,035 visible `#define` lines across 341 register macro groups. It starts in the middle of `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`, continues through Azalia/HDA root and stream descriptor fields, many display debug-indirect blocks, Azalia codec/pin fields, and ends in the middle of `AUDIO_DESCRIPTOR11`.

There are no functions, structs, enums, or executable statements in this chunk.

## APIs And Data Defined

- The public API surface is the set of generated bitfield macros consumed by AMDGPU display code and register-table macros.
- Each register field generally appears as a pair: one `__SHIFT` constant giving the bit position and one `_MASK` constant giving the field mask.
- Full-width data registers use masks such as `0xFFFFFFFFL`; narrow fields use explicit packed masks such as `0x0000000FL`, `0x0000FF00L`, or `0xFF000000L`.
- This header supplies field layout only. Register offsets and base indexes are defined in the matching DCN 4.1.0 offset header, not here.

Major visible macro families:

- Azalia/HDA endpoint/root immediate command fields:
  - Completion of `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_*`.
  - `AZROOT1_AZROOT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_DATA` and `..._INDEX`.
- HDA output stream descriptor fields for streams 0 through 7:
  - `AZSTREAM{0..7}_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` includes `STREAM_RESET`, `STREAM_RUN`, interrupt enables, `STRIPE_CONTROL`, `TRAFFIC_PRIORITY`, `STREAM_NUMBER`, completion/error status bits, and `FIFO_READY`.
  - Per-stream buffer and format registers define link position, cyclic buffer length, last valid index, FIFO size, audio format fields, BDL lower/upper base address fields, and link-position alias fields.
- Empty address-block markers:
  - Several HDCP, DIO, HUBP/HUBBUB, DP/DIG/AUX/HPD, encoder, power, and debug address blocks are present only as comments in this slice and have no visible field definitions.
- Color/format/debug conversion blocks:
  - `cnvc_cfg_cnvc_cfgdebugind` defines CNVC flow-control signals, dynamic clock status, ready/startup bits, request/ready handshakes, and register-to-floating-point conversion input/output snapshots.
  - `cm_cmdebugind` defines color-management flow-control, bypass/status fields, CSC/bias conversion snapshots, and mode/status bits.
- Writeback debug:
  - `mcif_wb0_mcif_wbdebugind` defines `ID01` through `ID12` writeback formatter, manager, arbiter, and P010 debug snapshots as full-width values.
- MPC/MPCC debug:
  - `mpc_ocsc_mpc_ocscdebugind` defines output CSC mode and coefficient-format debug fields for MPC outputs 0 through 3.
  - `mpcc0_mpccdebugind` through `mpcc3_mpccdebugind` repeat the same field layout for MPCC instances 0 through 3: source selection, top/bottom gains, background color components, control and stereomode control, top/bottom/OPP pixel samples, recout and MPC dimensions, and sideband state.
  - `mpcc_ogam{0..3}_mpcc_ogamdebugind` defines output-gamma control fields.
  - `mpcc_mcm{0..3}_mpcc_mcmdebugind` defines MCM/3D LUT and gamut remap debug fields.
- OTG debug:
  - `otg0_otgdebugind` through `otg3_otgdebugind` repeat `OTG_DBG_DATA1` through `OTG_DBG_DATA10`, scaler-interface status, DOUT data/blank/CRC RGB sample fields, and DOUT timing/control signal fields.
- Azalia codec and pin-control fields:
  - `azendpoint_f2codecind` defines converter format, channel/stream ID, digital converter flags, stripe/ramp controls, converter widget capabilities, supported sample rates and bit depths, stream formats, pin connection list and widget control, unsolicited response, pin sense, configuration defaults, speaker/channel allocation, downmix, ACP packet indexing/data, audio descriptors, multichannel enable fields, lipsync, HBR, sink-info indexing/data, multichannel mode, channel status override registers, association/status fields, LPIB snapshot fields, coding type, format-change reporting, wireless-display identification, remote keepalive, pin widget capabilities, pin capabilities, and connection-list length.
- Audio descriptor indirect fields:
  - `azendpoint_descriptorind` defines `AUDIO_DESCRIPTOR0` through visible beginning of `AUDIO_DESCRIPTOR11`, using the repeated fields `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and `SUPPORTED_FREQUENCIES_STEREO`.

## Control Flow

This chunk has no runtime control flow. Its macros are compile-time constants used by register helper code.

Typical consuming flow:

1. A DCN 4.1.0 implementation includes this shift/mask header together with the matching offset header.
2. Register-table macros paste symbolic register and field names into generated macro names.
3. Write/update helpers shift a field value by `__SHIFT`, mask with `_MASK`, and merge the result into a register value.
4. Read helpers apply `_MASK` and shift back by `__SHIFT` to decode hardware state.

The chunk indirectly affects runtime behavior because incorrect shift/mask values would cause consumers to read or write the wrong bits inside valid MMIO registers.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants describe hardware register state layouts for HDA/Azalia audio stream descriptors, audio codec/pin controls, display color-management debug state, MPCC composition/debug state, OTG debug state, and writeback debug state.
- State affected by consumers includes stream reset/run and interrupt control, audio BDL pointer programming, audio sample format programming, codec capability reporting, pin/sink metadata, multichannel/HBR/lipsync behavior, color pipeline debug snapshots, MPCC blend/sideband status, OTG timing/data debug output, and writeback debug readout.
- Several groups are repeated per instance. For example `AZSTREAM0_1` through `AZSTREAM7_1`, `MPCC0` through `MPCC3`, `MPCC_OGAM0` through `MPCC_OGAM3`, `MPCC_MCM0` through `MPCC_MCM3`, and `OTG0` through `OTG3` must remain instance-consistent.
- Some fields intentionally share the same bit position and mask under different names, such as `STREAM_TYPE` and `STREAM_TYPE_R` in `AZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.

## Dependencies

- This file depends on generated register naming consistency with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk provides field layouts but not register addresses.
- Consumers depend on AMD display register access/update helpers and generated register-list macros that paste register and field tokens into these names.
- The HDA/Azalia field names match HD Audio concepts such as stream descriptors, buffer descriptor lists, converter widgets, pin widgets, unsolicited responses, ELD/audio descriptors, and link-position-in-buffer snapshots.
- The display debug fields depend on the broader DCN pipeline model: CNVC, CM, MCIF writeback, MPC/MPCC, OGAM/MCM, and OTG debug paths.
- Empty address-block comments imply corresponding offset/register blocks may exist in the offset header or adjacent chunks even though no shift/mask fields are visible here.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can silently corrupt register programming or debug decoding.
- Macro names are part of the API. Token-pasting consumers require exact register, field, suffix, and instance naming.
- Shift/mask pairs must remain paired. Boundary-local checks must account for this chunk starting and ending inside macro groups.
- Instance-repeated groups must remain structurally identical where the generated hardware model intends repetition. Copying `MPCC0` masks into an `MPCC1` name with a missed instance token would compile but target the wrong generated symbol.
- Full-width debug/data fields with `0xFFFFFFFFL` masks are intentional and should not be narrowed without hardware-register proof.
- Empty address-block markers are not dead code by themselves; they preserve generated block ordering and may matter for comparing this file against the register database or offset header.
- This file is generated-style register metadata. Manual reformatting, renaming, or deduplication is high risk because downstream code often references these names through macros rather than direct textual search.

## Unresolved Cross-Chunk References

- The first visible line is only the mask half of `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`; its `__SHIFT` macro is immediately before this chunk.
- The surrounding `dcn_dcec_hda_azinputendpoint_azdec` address block begins before this range, so its full local context is outside this chunk.
- The chunk ends after the first two `AUDIO_DESCRIPTOR11` shift macros. The remaining `AUDIO_DESCRIPTOR11` shift/mask definitions, later audio descriptors, the following sink-info block, and the closing region of the header are outside this range.
- Offset definitions for every register named here are outside this chunk in the matching offset header.
- Runtime consumers that program or decode these fields are outside this header; this chunk alone cannot prove which fields are read-only, write-only, sticky, write-one-to-clear, or latched.


### chunk_eee9fb322239_0024 lines 57465-59966

# Chunk Research: chunk_eee9fb322239_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 57465-59966

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header segment for Azalia/HD-audio codec, stream, CRC, sink-info, and endpoint fields. It contains only preprocessor constants and register-name comments; there are no functions, structs, variables, branches, loops, or runtime statements.

The requested slice starts inside the global `AUDIO_DESCRIPTOR11` register definition, continues through sink information, input/output CRC result blocks, an input endpoint codec block, function/root codec fields, 16 stream latency/FIFO blocks, and full endpoint blocks for `AZF0ENDPOINT0` and `AZF0ENDPOINT1`. It then includes most of the `AZF0ENDPOINT2` block and ends after the first shift macro for `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`.

## APIs And Data Defined

The exported API is the standard generated register-bitfield macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` gives a bitfield start bit.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.

This line range contains 2,033 visible `#define` macros. Main groups are:

- Tail of global audio descriptor definitions: `AUDIO_DESCRIPTOR11` is partial at the slice start; `AUDIO_DESCRIPTOR12` and `AUDIO_DESCRIPTOR13` define max-channel, supported-frequency, descriptor-byte, and stereo-frequency fields.
- `azendpoint_sinkinfoind`: sink manufacturer/product IDs, sink description length, two 32-bit port IDs, and byte-wide `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`: 32-bit CRC result fields for channels 0-7 in input CRC banks and regular CRC banks.
- `azinputendpoint_f2codecind`: input-converter format, channel/stream ID, digital converter state, audio widget capabilities, supported size/rates, stream formats, input pin widget control, unsolicited response, pin sense, default configuration split registers, channel allocation, multichannel enable registers for channels 0-7, HBR, LPIB snapshot/value/timer, input status, infoframe, channel status low/high, and pin capabilities.
- `azroot_f2codecind`: vendor/device, revision, subordinate-node count, function power state, subsystem ID bytes, converter synchronization, reset, group type, supported size/rates, stream formats, and power state capabilities.
- `azf0stream0_streamind` through `azf0stream15_streamind`: each stream instance exposes FIFO size control, latency counter control, worst-case latency, cumulative latency, and cumulative request count fields.
- `azf0endpoint0_endpointind`, `azf0endpoint1_endpointind`, and most of `azf0endpoint2_endpointind`: repeated F0 output endpoint codec converter/pin fields. Each complete endpoint block covers converter widget capabilities, converter format, channel/stream ID, digital converter state, stream formats, size/rate capabilities, stripe control, ramp rate, pin widget/capability data, unsolicited response, pin sense, output enable, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel enable and enable2 maps, lipsync/HBR response, sink info bytes, hot-plug control, forced unsolicited response, default pin configuration, IEC 60958 channel-status override registers 0-8, association info, output status, LPIB snapshot/value/timer, coding type, format-changed state, wireless display identification, remote keepalive, audio enable status, audio enabled/disabled/format-changed interrupt status, and fine-grain clock-gating repeat disable. Endpoint 2 is incomplete at the end of this chunk.

Common field layouts include byte-packed description/infoframe fields, 4-bit nibbles for HDA pin configuration and channel identifiers, one-bit enable/status flags, 7-bit channel status `CC`, full 32-bit counters/status words, and repeated `FLAG`/`MASK`/`TYPE` interrupt triplets.

## Control Flow

There is no executable software control flow in this header slice. The file order is generated register order: address-block comment, register comment, shift macros, then mask macros for the same fields.

The implied external control flow is in driver code outside this file:

1. Select the DCN 4.1.0 register offset from the companion offset header.
2. Use these shift/mask constants with AMDGPU/DC register helpers to pack a write value, extract a read value, or perform a read-modify-write.
3. Follow hardware sequencing for Azalia codec setup, stream accounting, sink information publication, CRC capture, endpoint hot-plug/audio enable state, unsolicited responses, format-change notifications, and LPIB snapshot reads.

The sequencing itself is not represented here. For example, setting converter format, stream ID, pin output enable, multichannel maps, and hot-plug/audio-enable state likely has ordering requirements in the display audio driver or hardware specification, but this chunk only provides bit positions.

## State And Side Effects

The macros create no runtime state and have no side effects beyond defining preprocessor symbols.

When consumed by register access code, the constants describe mutable hardware or hardware-reported state:

- Sink identity/state: manufacturer ID, product ID, sink description length/text bytes, and port IDs.
- CRC state: per-channel input and output CRC result registers for two banks.
- Input endpoint state: audio sample format fields, stream/channel routing, digital converter flags, widget and pin capabilities, unsolicited response tag/enable bits, pin-sense data, HDA default configuration, channel allocation, multichannel enable/mute/channel IDs, HBR capability/enable, LPIB snapshot/control, input activity and infoframe status, and channel status words.
- Root/function state: power state, function reset, converter synchronization, subsystem ID bytes, subordinate node count, group type, stream format capability, power state capability, and size/rate capability.
- Stream state: FIFO sizes and latency/request counters for streams 0-15.
- Output endpoint state: converter/pin capabilities, output format/routing, digital converter control, stripe/ramp configuration, pin output enable, speaker/channel allocation, ACP packet fields, audio descriptors, multichannel maps, lipsync and HBR responses, sink information mirrors, hot-plug clock/audio flags, forced unsolicited responses, IEC 60958 channel-status overrides, association info, output-active status, LPIB state, coding type, format change reason/response, wireless display ID, remote keepalive, audio enable state, interrupt status masks/types, and endpoint clock-gating repeat disable.

Some fields are likely read-only status or capability fields, others are writable controls, and interrupt fields may include sticky or write-one-to-clear behavior. This header does not encode access permissions, reset values, legal enum encodings, polling rules, or clear semantics.

## Dependencies

This `_sh_mask` header is useful only with generated register address definitions, especially:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

Runtime users also depend on AMDGPU display/audio register helper macros that combine an offset with `__SHIFT` and `_MASK` values. Semantic enum values are not in this DCN 4.1.0 file; related Azalia format enums are visible in other ASIC-family enum headers such as `navi10_enum.h`, `soc21_enum.h`, and `vega10_enum.h`, but their applicability to DCN 4.1.0 must be confirmed before reuse.

The authoritative semantic dependency is the DCN 4.1.0 hardware register database or specification. It is needed to determine access type, reset/default values, reserved encodings, interrupt clear behavior, and the safe programming order for codec, pin, stream, CRC, and endpoint state.

## Risks And Invariants

- The slice begins mid-register: `AUDIO_DESCRIPTOR11` has only the `DESCRIPTOR_BYTE_2` and `SUPPORTED_FREQUENCIES_STEREO` shift definitions plus all masks visible here. Its earlier shift fields and comment are in the previous chunk.
- The slice ends mid-register: `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS` only includes `AUDIO_ENABLED_FLAG__SHIFT` here; the remaining shifts and masks are in the next chunk.
- Endpoint blocks are highly repetitive across endpoint 0, 1, and 2. Repetition is intentional instance data; deduplicating or renaming without preserving the endpoint number would target the wrong hardware instance.
- Stream blocks 0-15 have identical field layouts but unique macro prefixes. Consumers must keep stream index and register offset aligned.
- Many fields use full-width `0xFFFFFFFFL` masks for counters, CRC values, port IDs, association info, and status words. Treating these as signed or truncating them through narrower helper types would corrupt values.
- Interrupt status registers expose `*_FLAG`, `*_MASK`, and `*_TYPE` fields. The naming does not reveal whether flags are level, edge, sticky, write-one-to-clear, or masked before/after latching.
- Capability/status-looking fields such as `*_CAPABILITY`, `*_SUPPORTED_*`, `*_STATUS`, `*_OUTPUT_ACTIVE`, `*_PRESENCE_DETECT`, and CRC/counter fields should not be assumed writable just because masks are generated.
- Control fields such as `OUT_ENABLE`, `DIGEN`, `HBR_ENABLE`, `AUDIO_ENABLED`, forced unsolicited response, format-change ACK enable, clock-gating disable, remote keepalive enable, and multichannel enables likely affect live audio behavior and should be changed only under the display audio driver's ordering rules.
- HDA/IEC 60958 format fields have reserved encodings in related enum headers. The masks alone do not validate legal sample rates, bit depths, channel counts, or channel-status override values.

## Unresolved Cross-Chunk References

- Previous chunk context is required to reconstruct the full `AUDIO_DESCRIPTOR11` register and the earlier global `AUDIO_DESCRIPTOR*` sequence.
- Next chunk context is required to complete `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`, then continue endpoint 2 disabled/format-changed interrupt fields and the following `azf0endpoint3_endpointind` block.
- The companion `dcn_4_1_0_offset.h` file is required to map every macro group in this chunk to concrete register addresses.
- Driver sources outside this generated header are needed to identify which fields are actively programmed for DCN 4.1.0 display audio, which are only exposed for diagnostics, and which require polling, acknowledgements, or interrupt clearing.
- Hardware documentation or the original register database is needed to resolve reset values, access modes, legal enum values, and side effects for Azalia codec input/output endpoints, stream latency counters, CRC capture, sink info, hot-plug/audio enable state, and IEC 60958 channel-status overrides.


### chunk_cb19a5ba1824_0025 lines 59967-62332

# Chunk Research: chunk_cb19a5ba1824_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 59967-62332

## Scope

This chunk is a generated bitfield mask/shift slice from the DCN 4.1.0 register field header. It covers Azalia/HDA function-0 endpoint-indirect register fields for display audio endpoints.

The range starts in the middle of the `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS` field block, then contains the tail of endpoint 2 audio status/control fields. It includes complete endpoint-indirect address blocks for `azf0endpoint3_endpointind`, `azf0endpoint4_endpointind`, `azf0endpoint5_endpointind`, and `azf0endpoint6_endpointind`, and it begins `azf0endpoint7_endpointind` through part of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`.

The content is data-only C preprocessor material. It contains no functions, structs, enums, inline helpers, or executable statements. The visible API surface is 2,057 `#define` directives: 1,029 `__SHIFT` constants and 1,028 `_MASK` constants. The one-count mismatch is expected for this line range because the chunk ends before two endpoint 7 ACP data masks that appear on lines 62333-62334.

## APIs And Data Defined

- The public names are generated field macros of the form `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>__SHIFT` and `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the low bit position for a register field. `_MASK` macros define the bit mask used to extract, clear, or program that field.
- Endpoint 2 coverage is only the end of the endpoint block: audio enabled/disabled/format-changed interrupt status fields and endpoint fine-grain clock-gating repeater disable.
- Endpoints 3-6 each expose the same complete visible field set in this chunk. The repeated register families include converter widget capabilities, converter format, channel/stream ID, digital converter control, supported stream formats, supported size/rates, stripe control, ramp rate, pin widget capabilities, pin capabilities, unsolicited response controls, pin sense, widget output enable, channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel enable/control fields, lipsync/HBR responses, sink info 0-8, hot-plug control, forced unsolicited response, default pin configuration, channel status overrides 0-8, association info, digital output status, LPIB snapshot/LPIB timer, coding type, format-change status, wireless display identification, remote keepalive, audio enable status, audio interrupt statuses, and endpoint FGCG repeater disable.
- Endpoint 7 coverage begins a new repeated block. It includes converter fields, pin capability/control fields, channel speaker fields, and the beginning of ACP data. Audio descriptor and later endpoint 7 fields continue outside the requested range.
- Representative field groups include:
  - Audio format and stream programming: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, `STREAM_TYPE`, `CHANNEL_ID`, and `STREAM_ID`.
  - Digital/HDMI/DP audio behavior: `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, `KEEPALIVE`, `HDMI_CONNECTION`, `DP_CONNECTION`, and channel/speaker allocation fields.
  - Display audio metadata: ACP packet fields, audio descriptor fields, sink info bytes, channel status override bytes, coding type, format-change reason/response, wireless display identification, and remote keepalive.
  - Interrupt/status fields: audio enabled, disabled, and format-changed flags, masks, and type fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through preprocessor expansion by DCN 4.0.1 display code that includes `dcn_4_1_0_sh_mask.h` together with the matching offset header.

The typical consuming flow is:

1. A DCN 4.0.1 source file includes `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Register helper macros paste a register and field name into field constants such as `REG__FIELD_MASK` and `REG__FIELD__SHIFT`.
3. Helper code uses the mask and shift to extract, compare, or update MMIO field values.
4. The matching offset header and base-index macros determine which register address is read or written; this header determines which bits within that register are touched.

Incorrect constants in this chunk can therefore redirect field updates within otherwise correct MMIO register accesses. That can affect display audio setup, audio enable/disable interrupt handling, HDMI/DP audio metadata, stream format programming, channel allocation, and keepalive/format-change behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants become compile-time data used by register access helpers.
- State affected by consumers includes Azalia endpoint converter state, stream/channel routing, digital converter flags, pin capabilities and controls, HDMI/DP speaker/channel metadata, audio descriptors, sink information, multichannel enablement, LPIB snapshots, coding type, format-change status, remote keepalive, audio enable status, and endpoint audio interrupt status.
- The endpoint number embedded in each macro name is part of the hardware state contract. Endpoints 3-6 repeat the same field layout, but each prefix targets a distinct audio endpoint when paired with the corresponding offset definitions.
- The masks are 32-bit register-field constants with `L` suffixes. Consumers may cast or combine them with 32-bit register values; sign or width assumptions should remain consistent with existing generated headers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes this header and uses `__SHIFT`/`_MASK` lists to initialize DCN 4.0.1 register field tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c` includes this header and token-pastes `_MASK` names when building interrupt source information.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c` includes this header and builds DMUB field masks/shifts with `FD_MASK` and `FD_SHIFT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c` also include the matching DCN 4.1.0 offset and mask headers.
- The matching address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk only defines bit positions and masks, not register offsets.
- Field-access helpers come from the AMD display register helper infrastructure, including macros shaped like `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, `REG_UPDATE`, and token-pasted mask/shift list macros in the DC code.
- Neighbor DCN/DCE generated mask headers contain closely related Azalia endpoint definitions, but this file is the DCN 4.1.0 field contract used by the local DCN 4.0.1 code paths.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can compile cleanly while causing consumers to read or update the wrong bitfield.
- Shift/mask pairs must remain aligned. A mask with the right field width but the wrong shift, or vice versa, will corrupt neighboring bits in audio endpoint registers.
- Endpoint prefixes are semantically significant. Copying endpoint 3 field names or values into endpoint 4-7 definitions with an incorrect prefix would still look regular but would break token-pasting consumers or target the wrong endpoint table.
- Repetition across endpoints is expected. Validators should treat the endpoint 3-6 blocks as intentionally isomorphic rather than duplicate dead text.
- The chunk starts inside `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`; the `AUDIO_ENABLED_FLAG__SHIFT` line and register comment are immediately before this range. Chunk-local pair checks will see a partial endpoint 2 register block.
- The chunk ends inside `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`; `ACP_TYPE_DEPENDENT_BYTE0_MASK` and `ACP_TYPE_DEPENDENT_BYTE1_MASK` are immediately after this range. Chunk-local pair checks will see missing masks for the last two visible endpoint 7 ACP shifts.
- Manual edits are high risk because this is generated hardware-description material. Regeneration from the authoritative register database is safer than hand-editing individual values unless a hardware erratum or targeted patch explains the change.

## Unresolved Cross-Chunk References

- Lines before 59967 contain the beginning of the endpoint 2 block, including earlier endpoint 2 converter/pin fields and the first line of `AZF0ENDPOINT2_AZALIA_F0_AUDIO_ENABLED_INT_STATUS`.
- Lines after 62332 contain the rest of endpoint 7 ACP data, endpoint 7 audio descriptors, later endpoint 7 controls/status fields, and the remainder of the generated header.
- Register offsets and endpoint-indirect address values are outside this chunk in `dcn_4_1_0_offset.h`; this chunk cannot resolve absolute MMIO addresses by itself.
- The runtime call sites that decide when to program audio endpoint fields are outside this chunk, primarily in DC resource/audio/link/IRQ/DMUB paths.
- The generator source or hardware register database that explains the endpoint count, ordering, reserved gaps, and any DCN 4.1.0-specific differences is not visible in this requested range.


### chunk_aa820a42715e_0026 lines 62333-64603

# Chunk Research: chunk_aa820a42715e_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 62333-64603

## Scope

This chunk is a generated DCN 4.1.0 register shift/mask header slice for Azalia/HDA audio endpoint register fields. It contains C preprocessor constants only: no functions, structs, enums, includes, or executable statements.

The range starts inside `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`, exposing only the final two ACP data mask defines for `ACP_TYPE_DEPENDENT_BYTE0` and `ACP_TYPE_DEPENDENT_BYTE1`. It then covers the remainder of the output endpoint 7 pin-control/audio status field definitions, complete input endpoint blocks 0 through 6, and the beginning of input endpoint 7 through `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES__PROCESSING_WIDGET_MASK`.

The chunk contains 2,271 lines, including 2,025 `#define` lines. Within this line range there are 1,015 visible `__SHIFT` macros and 1,010 visible `_MASK` macros; the mismatch is caused by the requested range starting and ending in the middle of register field groups.

## APIs And Data Defined

The public API surface is a set of preprocessor constants named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are consumed with matching register offset macros from `dcn_4_1_0_offset.h` and register access helpers that construct, read, write, or update bitfields. The naming convention is part of the API because AMD display code commonly uses token-pasting register/field macros.

Major output endpoint 7 groups in this chunk include:

- Audio descriptor fields `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, with repeated `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and `DESCRIPTOR_BYTE_2` fields; descriptor 0 also exposes `SUPPORTED_FREQUENCIES_STEREO`.
- Multichannel configuration via `MULTICHANNEL_ENABLE`, `MULTICHANNEL_ENABLE2`, and `MULTICHANNEL_MODE`, mapping enable, mute, and channel-id bits for channel pairs or odd-numbered channels.
- HDMI/DP audio response and sink metadata registers: `RESPONSE_LIPSYNC`, `RESPONSE_HBR`, `SINK_INFO0` through `SINK_INFO8`, `HOT_PLUG_CONTROL`, `UNSOLICITED_RESPONSE_FORCE`, and `RESPONSE_CONFIGURATION_DEFAULT`.
- IEC 60958 channel-status override groups `CODEC_CS_OVERRIDE_0` through `CODEC_CS_OVERRIDE_8`, covering mode/source, clock accuracy, word length, sampling frequency, original sampling frequency, CGMS-A, MPEG surround, and channel-number override fields.
- Runtime/status fields for association info, digital output activity, LPIB snapshot and timer state, coding type, format-change notification/acknowledgment, wireless display identification, remote keepalive, audio enable status, audio enabled/disabled/format-changed interrupt status, and endpoint fine-grain clock-gating reporting disable.

The complete input endpoint 0-6 blocks repeat the same register-field shape for each `azf0inputendpointN_inputendpointind` address block:

- Converter audio widget capabilities: channel capability, amplifier presence, override bits, format override, stripe, processing widget, unsolicited response support, connection list, digital/power-control/LR-swap flags, delay, and widget type.
- Converter format and stream routing: number of channels, bits per sample, sample divisor/multiple/base rate, stream type, channel id, stream id, digital converter status/control bits, stream formats, and supported sample sizes/rates.
- Input pin audio widget and pin capabilities: impedance sense, trigger/jack/headphone/output/input/balanced/HDMI/VREF/EAPD/DP capability bits.
- Input pin controls and responses: unsolicited response tag/enable, input pin sense, widget `IN_ENABLE`, multichannel enable/mute/channel-id fields, HBR capable/enable, channel allocation, hot-plug audio enable, forced unsolicited response payload, configuration default, LPIB snapshot/LPIB/timer registers, input activity/status notifications, and infoframe channel/allocation/valid fields.

Input endpoint 7 begins at line 64507 and is only partially included. The visible portion covers converter capabilities, converter format, channel/stream id, digital converter fields, stream formats, supported size/rates, and the first part of input pin audio widget capabilities.

## Control Flow

There is no runtime control flow in this header chunk. All effects are indirect through compile-time macro expansion in DCN 4.1.0 display/audio code.

The normal consuming flow is:

1. A DCN 4.1.0 source file includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h` file.
2. Register-list macros bind a symbolic register offset to the corresponding field shift and mask macros.
3. Register access helpers use the `__SHIFT` and `_MASK` constants to pack bitfield values into 32-bit MMIO register writes or extract fields from MMIO reads.
4. Hardware state changes occur only when consumers use these constants to program Azalia endpoint registers.

Because this chunk is field metadata, a bad constant does not branch locally, but it can make downstream code update the wrong bits when enabling audio, programming stream formats, reporting hot-plug state, configuring channel allocation, or acknowledging status changes.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes itself. Its constants describe bit layout for hardware state owned by the DCN 4.1.0 Azalia controller and endpoint indexed register blocks.

Consumer-visible state represented by these fields includes:

- Audio format capabilities and advertised descriptors.
- HDMI/DP sink information, lip-sync values, HBR capability/enablement, and channel allocation.
- Per-endpoint multichannel enablement, mute state, and channel mapping.
- Digital converter and IEC 60958 channel-status override state.
- Hot-plug/audio-enabled state and unsolicited response payload/enable bits.
- Input stream and input pin status, including input activity, infoframe validity, LPIB counters, and timer snapshots.
- Interrupt status/mask/type bits for endpoint 7 audio enabled, disabled, and format-changed notifications.
- Endpoint clock-gating reporting control through `ENDPOINT_FGCG_REP_DIS`.

The masks use 32-bit values with an `L` suffix, while some narrower 16-bit style masks later in the file are outside this range. Field widths vary from single-bit booleans to full-register `0xFFFFFFFFL` data fields such as association info, stream formats, LPIB, and timer snapshots.

## Dependencies

- The matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk only defines field positions and masks, not register addresses.
- DCN 4.1.0 users include this file from:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`
- Higher-level dependencies are AMD display register access macros and helpers that combine offsets, base indexes, shifts, and masks. This file does not define those helpers.
- The field names mirror HDA/Azalia, HDMI, DisplayPort, and IEC 60958 concepts, so semantic correctness depends on the generated ASIC register database and audio/display hardware contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Changing a shift or mask can silently pack or extract the wrong bits from MMIO registers.
- Shift/mask pairs must stay aligned. For a field named `X`, `X__SHIFT` and `X_MASK` must describe the same bit range.
- The chunk boundaries are incomplete. Line 62333 begins after the shifts and earlier masks for `ACP_DATA`; line 64603 ends before the remaining masks for input endpoint 7 pin audio widget capabilities.
- Repeated input endpoint blocks 0-6 are intentionally near-identical except for the endpoint instance number. Copy/paste or generator errors that leave one prefix mismatched would still look plausible but would break token-pasting consumers or target the wrong endpoint.
- Output endpoint 7 and input endpoint N fields are similar but not interchangeable. For example, output pin widget control uses output-oriented fields in neighboring lines, while input endpoint pin widget control exposes `IN_ENABLE`.
- Some fields are status or acknowledgment related, such as `FORMAT_CHANGED`, input activity UR enables, and audio interrupt status masks. Incorrect masks can cause lost notifications or failure to acknowledge hardware events.
- Full-register masks such as `0xFFFFFFFFL` must be preserved as unsigned bit patterns in consumers; signedness assumptions in downstream code can be hazardous even though this header itself is conventional generated C.
- The `AUDIO_ENABLED_MASK_MASK`, `AUDIO_DISABLED_MASK_MASK`, and `AUDIO_FORMAT_CHANGED_MASK_MASK` names are mechanically generated from fields that include `MASK`; the doubled word is intentional and should not be "cleaned up."

## Unresolved Cross-Chunk References

- Lines before 62333 contain the start of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`, including the `ACP_INDEX`, `SUPPORTS_AI`, `ACP_PACKET_ENABLE`, and `ACP_TYPE` shifts/masks plus the shifts corresponding to the two masks visible at this chunk's start.
- Lines after 64603 contain the rest of `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, then the remaining input endpoint 7 pin capability/control/status fields.
- The preceding chunk likely contains earlier output endpoint 7 pin parameter/control fields such as pin capabilities, unsolicited response, pin sense, widget control, channel speaker, and the beginning of ACP data.
- The following chunk transitions after input endpoint 7 into later address blocks such as DSCC/DPCSSYS debug/PHY-related register fields, so endpoint 7 completion and the next hardware domain boundary must be merged across chunks.
- Actual register addresses, base indexes, and instance address blocks are unresolved here and require `dcn_4_1_0_offset.h` plus the DCN 4.1.0 register table consumers.


### chunk_61bf1ae61935_0027 lines 64604-67011

# Chunk Research: chunk_61bf1ae61935_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 64604-67011

## Scope

This chunk is a generated C preprocessor register-field header slice for AMD DCN 4.1.0 ASIC registers. It contains only `#define` constants for bit shifts and masks; there are no functions, structs, enums, runtime branches, or direct register reads/writes in this range.

The chunk starts in the tail of the `AZF0INPUTENDPOINT7` Azalia/HD-audio input endpoint field definitions and then enters the `dpcssys_cr0_rdpcstxcrind` address block. Most of the range describes DisplayPort/PHY-related CR0 super/lane register fields for MPLL A/B clocks, analog support circuitry, RTUNE, lane 0 transmitter and receiver overrides, statistics, and analog TX override/status fields.

## APIs and Exports

The exported interface is a dense set of preprocessor macros following the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible macro families are:

- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_*`: endpoint 7 audio codec input pin capabilities and controls. This includes pin capabilities, unsolicited response controls, input pin sense, widget input enable, multichannel enable fields for channels 0-7, HBR response, channel allocation, hot-plug/audio enable, configuration default fields, LPIB snapshot/timer state, input status, and infoframe fields.
- `DPCSSYS_CR0_SUP_DIG_*`: digital CR0 support fields for reference clock overrides, MPLLA/MPLLB overrides, ASIC inputs, divided/HDMI clocks, SUP override input/output state, level overrides, PMA version, MPLL power-control state, spread-spectrum, RTUNE configuration/status, and digital-to-analog override outputs.
- `DPCSSYS_CR0_SUP_ANA_*`: analog CR0 support fields for prescaler, RTUNE, bandgap, vref generation, pre-regulators, MPLLAB misc/override/ATB/control registers, PMIX, and PLL control/timing/status.
- `DPCSSYS_CR0_LANE0_DIG_*`: lane 0 digital ASIC override and ASIC input/output fields, TX power-state/timing fields, DCC DAC controls, TX clock alignment, LBERT control, RX statistic match/control/count fields, and lane analog override/status views.

These macros are intended to be consumed by AMDGPU/DCN register access helper code that combines the register offset macros from companion headers with these shift/mask constants. The macros form a source-level ABI for driver code and generated register programming tables; changing names or values would break compile-time references or hardware bit extraction.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. Driver code includes this header, usually alongside offset/register-list headers for the same ASIC generation.
2. Register helper macros or inline functions reference a field's `_MASK` and `__SHIFT` pair.
3. The compiler substitutes numeric bit positions and masks into register read/modify/write operations implemented elsewhere.

Within the file, the content is ordered by generated register blocks rather than by C dependencies. Each comment line names the next register, followed by all visible shift definitions for that register and then all masks for the same fields.

## State Modeled

Although the header has no C variables, it models hardware state layout:

- Audio input endpoint state: endpoint 7 pin capabilities, input presence/impedance sense, multichannel channel IDs/mute/enable state, hot-plug audio enable, unsolicited-response payloads, LPIB snapshots, activity status, and audio infoframe metadata.
- CR0 reference/MPLL state: reference clock selection/override, MPLLA/MPLLB enable, standby, frequency, fractional-N parameters, spread-spectrum peak/stepsize, charge-pump tuning, divided clocks, HDMI pixel/div clocks, lock/power timers, calibration, and PLL lock/status bits.
- Analog support state: prescaler and RTUNE controls, bandgap/vref controls, pre-vreg controls, MPLLAB control registers, PMIX selection, analog status bits, and analog override outputs.
- Lane 0 TX/RX state: loopback controls, TX request/pstate/rate/width/data enable, TX main/pre/post cursor controls, detect-RX and clock-ready overrides, resets, boost and transceiver mode controls, TX/RX acknowledgements, RX adaptation status, TX power-state settings, DCC DAC calibration/control, LBERT controls, RX pattern/statistic counters, TX analog clock/data/reset/rate/termination/equalization/DCC controls, and TX analog status.

Most DPCSSYS fields in this chunk are 16-bit masks with many `RESERVED_*` ranges. The earlier Azalia fields include 32-bit masks such as `0xFFFFFFFFL`, `0x80000000L`, and multi-byte channel/infoframe fields.

## Dependencies and Integration

This chunk depends on naming and value consistency with the rest of `dcn_4_1_0_sh_mask.h` and with companion generated register offset/address headers for DCN 4.1.0. The shift/mask constants are meaningful only when paired with the matching register address definitions and with the AMDGPU/DCN register access macros that know how to pack and unpack fields.

The `AZF0INPUTENDPOINT7` definitions are part of a repeated endpoint schema likely shared with adjacent endpoint chunks. The `DPCSSYS_CR0_*` definitions are part of a repeated PHY/clock/lane schema; lane 0 fields here likely correspond to similar lane 1+ groups elsewhere in the file. The A/B MPLL groups are intentionally duplicated with parallel names and masks, so consumers can select MPLLA or MPLLB while using the same field layout.

Visible dependencies are purely textual/preprocessor dependencies. There are no local includes, type references, or calls in this line range.

## Risks and Edge Cases

- Generated-header fragility: any shift/mask typo silently misprograms hardware fields. This is especially risky for power, PLL, analog, and lane TX fields because many adjacent bits have enable/override pairs.
- Reserved-bit exposure: the header defines masks for reserved ranges. Code using full-register writes must avoid treating reserved masks as safe writable fields unless hardware documentation explicitly permits it.
- Width mismatch risk: Azalia fields include 32-bit masks, while most DPCSSYS CR0 fields here use 16-bit masks. Consumers must use the correct register width and helper path.
- Repetition risk: MPLLA/MPLLB and lane override groups are nearly identical. Copy/paste or generator mapping errors can be hard to spot because the layouts intentionally mirror each other.
- Partial chunk boundary: this chunk begins and ends inside larger logical register families, so whole-file interpretation requires adjacent chunks.

## Unresolved Cross-Chunk References

- Lines 64604-64610 are the tail of `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; the register comment and initial shift definitions are in the previous chunk.
- Several empty address block comments at lines 64765-64780 (`dscc`, `dscc_dispclk`, `dsccif`, `dsc_top`, `dwb_top`, `dwbcp`) likely correspond to blocks with no visible field definitions here or with definitions in other generated files/chunks.
- The `dpcssys_cr0_rdpcstxcrind` block begins at line 64783 and continues beyond this chunk. The current slice ends at line 67011 after the shift definitions for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT_2`; the matching masks for that register start at line 67012 and are outside the requested range.
- The next register comment, `DPCSSYS_CR0_LANE0_ANA_TX_OVRD_MEAS`, appears after the requested end line and is not covered except as the next visible continuation point.
- Lane 0 naming suggests corresponding lane 1+ definitions may appear later and should be compared during merge to identify shared schemas and lane-specific differences.


### chunk_0dbc75c9bad2_0028 lines 67012-69402

# Chunk Research: chunk_0dbc75c9bad2_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 67012-69402

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR0 lane register fields. It contains only C preprocessor macros and register-block comments. There are no functions, structs, enums, inline helpers, includes, conditionals, or executable statements.

The range starts in the middle of `DPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT_2`, then finishes lane 0 analog TX field masks, covers a large lane 1 digital/ASIC/PHY control span, and ends in the middle of `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`. The visible chunk has 2,182 `#define` lines across 209 register comments; 1,089 visible field macros are `__SHIFT` definitions and 1,093 are `_MASK` definitions. The shift/mask count mismatch is expected from partial register blocks at both boundaries.

## APIs And Data Defined

- The public API surface is generated `#define` constants named `DPCSSYS_CR0_LANE[0|1]_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR0_LANE[0|1]_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define the bit position of each hardware field. `_MASK` values define the field bitmask inside a 16-bit register word, almost always with `L` suffix literals such as `0x0001L`, `0x00FFL`, or `0xFFFFL`.
- The chunk is field metadata only; companion offset/address macros and any accessors live elsewhere.
- Sixteen visible register comments belong to lane 0. These complete the lane 0 analog TX region for measurement override, TX power override, alternate bus/ATB measurement, DCC DAC control, TX termination code, TX clocks, miscellaneous drive controls, TX mux/vreg controls, and reserved/non-connected fields.
- The remaining 193 visible register comments belong to lane 1. Major groups are lane/ASIC override inputs and actual ASIC inputs, TX/RX power-control and timing, TX DCC DAC programming, TX clock alignment and LBERT, RX VCO calibration, RX CDR/DPLL controls, RX adaptation/status/statistics blocks, MPHY low-speed PWM/termination controls, digital-to-analog TX/RX override outputs, analog status readbacks, and final lane 1 analog TX/RX direct-control fields.

Important visible field families include:

- Lane 1 ASIC override controls for TX/RX request, data enable, pstate, rate, width, reset, invert, low-power detect, PLL selection, HDMI mode, PMA extended FIFO, MPHY mode, boost, DC coupling, DCC bypass, CDR tracking, SSC, alignment, termination, IQ phase adjustment, and EQ settings.
- Lane 1 ASIC actual signal mirrors for TX/RX control, EQ, CDR/VCO load values, ACK/VALID/adaptation status, and loopback signals.
- TX power-state programming for P0, P0S, P1, and P2, including analog refgen, VCM hold, clocks, reset, serial enable, digital clock, data enable, RX-detect allow, VBOOST allow, and DCC compensation calibration.
- RX power-state programming for P0, P0S, P1, and P2, including AFE, clock regulator, clock enable, deserializer, CDR, VCO reset/calibration/continuous calibration, and digital clock enable.
- RX VCO calibration controls and status for fixed counts, calibration reset/continuous calibration, tune start/steps, skip bits, timing windows, final counters, and up/too-fast/correct status.
- RX adaptation controls for CTLE, VGA, attenuation, DFE taps, thresholds, mu values, reset bits, status readback codes, DFE DAC offsets, slicer controls, and DAC control selectors.
- RX statistics controls for pattern masks/matches, sample count, seven stat counters, clock/comparator timing, stop, valid-loss handling, and delayed data/scope selection.
- Digital-to-analog override outputs for TX data/refgen/clock/reset/serial/rate/RX-detect, TX term code and EQ leg controls, RX data-rate/DFE/adaptation/loopback clock, RX power, VCO frequency tune, RX calibration DACs, AFE attenuation/VGA/CTLE, scope, slicers, IQ phase, terminal code, MPHY SQ/PWM, signal detect, and TX DCC DAC controls.
- Analog direct-control registers for lane 1 TX measurement/power/clock/DCC/termination/vreg/reserved fields and RX clock/CDR/deserializer/slicer/power/SQ/calibration fields.

## Control Flow

There is no runtime control flow in this chunk. All behavior is indirect through code that includes this header and uses token-pasted register/field names with MMIO helpers.

The typical consuming flow is:

1. A DCN 4.1.0 display or PHY source includes this generated `*_sh_mask.h` header together with the matching offset header.
2. Register accessor macros paste a register and field name into `DPCSSYS_CR0_LANE1_...__FIELD__SHIFT` and `..._MASK`.
3. The consumer shifts a field value by the `__SHIFT`, masks it with `_MASK`, then writes or updates the underlying MMIO register.
4. Readback paths apply the same mask and shift to extract field state from hardware.

The macro groups imply several hardware state-machine sequences even though they are not implemented here: TX/RX pstate transitions, DCC DAC request/ack handshakes, VCO calibration reset/run/status polling, CDR/DPLL programming, RX adaptation start/reset/status collection, stat-counter start/stop/sample completion, and digital override enable/data pairs.

## State And Data Effects

- This header slice has no mutable software state and performs no hardware I/O by itself.
- Consumers use these constants to modify hardware state in DPCSSYS CR0 lanes, mainly lane 1 in this chunk.
- Fields ending in `_OVRD_EN`, `OVRD_...`, or `..._OVRD_EN` are override gates. Their paired value fields only affect hardware when the corresponding enable bit is asserted by a consumer.
- Fields named `REQ`, `ACK`, `START`, `STOP`, `RESET`, `*_CLK`, `*_SELF_CLEAR_DISABLE`, and `*_DONE` form implied command/status or pulse-style protocols. Incorrect masking can leave a request unacknowledged, suppress self-clearing pulses, or poll the wrong status bit.
- Timing and counter fields such as `TX_VCM_HOLD_TIME_*`, `TX_RXDET_TIME`, `RX_AFE_EN_TIME`, `RX_FAST_START_TIME`, `RX_VCO_STARTUP_TIME`, `SMPL_CNT1`, and `STAT_CNT_*` encode multi-bit values rather than booleans.
- Some logical values are split across registers, for example `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, `TX_VBOOST_DIS_TIME_12_0` plus `TX_VBOOST_DIS_TIME_13`, `RX_REF_LD_VAL_5_0` plus `RX_REF_LD_VAL_6`, TX EQ leg pull enable/direction fields, and RX statistics pattern/mask high/low halves.

## Dependencies

- The matching offset header is expected to define the MMIO register addresses for these field macros. This chunk only defines bit layout.
- Consumers depend on AMD display register helpers that combine offsets with masks/shifts, commonly via generated register-list structures and macros in the DRM AMD display/DCN code.
- This file is generated register metadata; its authoritative source is likely an ASIC register database outside the repository source slice.
- Lane 0 and lane 1 field layouts are strongly related. The lane 1 analog TX fields in lines 69048-69273 mirror the lane 0 analog TX fields in lines 67018-67243, which helps consumers or generators reuse per-lane logic by substituting the lane number.
- DCC, VCO, adaptation, statistics, and MPHY groups depend on hardware protocols not defined in this header. Correct use requires neighboring driver code and hardware sequencing documentation.

## Risks And Invariants

- Exact numeric mask/shift fidelity is the primary invariant. A one-bit error can corrupt PHY power sequencing, link training, equalization, VCO calibration, DCC compensation, signal detect, or debug/statistics collection.
- Field names are part of the API. Token-pasting consumers require exact register and field spelling, including lane number, block name, suffix ordering, and spellings such as `TRESH`, `PTTRN`, `OVRD`, `ADPT`, and `PHUG`/`FRUG`.
- Shift/mask pairs must remain consistent: for each complete field, the mask should match the bit width implied by the shift and neighboring fields. Local mismatch checks must account for the chunk starting and ending mid-register.
- Reserved, `NC*`, and `RSVD*` fields are still defined masks. Driver code should generally preserve them on read-modify-write unless the hardware contract says otherwise.
- Many fields are boolean single-bit gates next to multi-bit value fields. Treating a multi-bit field such as pstate, rate, width, EQ taps, VCO tune, DPLL frequency, DAC control, or statistic counter as a boolean would silently produce wrong programming.
- Handshake fields such as DCC DAC `REQ`/`ACK`, RX statistic `SC1_START`/`SC1_STOP`/`SMPL_CNT1_DONE`, and VCO calibration done/status fields must be sequenced by consumers. This header does not enforce ordering or waits.
- Cross-lane copy mistakes are plausible because lane 0 and lane 1 analog TX blocks have nearly identical field names and masks. A lane 0 macro used for lane 1 would compile only if referenced explicitly, but would target the wrong register field set when paired with offsets.
- The header is not self-contained at this range. A parser that expects complete register comments with both shift and mask sets will flag false positives at the first and last visible blocks.

## Unresolved Cross-Chunk References

- Lines before 67012 contain the comment and `__SHIFT` definitions for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT_2`; this chunk only sees its mask tail.
- Lines after 69402 contain the remaining masks for `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`, including at least the override and reserved mask definitions implied by the visible shifts.
- The offset/address macros for these registers are outside this chunk, so absolute MMIO addresses and base-index placement cannot be resolved here.
- Driver code that consumes these fields is outside this chunk; the actual sequences for power states, calibration, DCC DAC handshakes, adaptation, statistics, and override programming remain external.
- Later lane 1 analog RX registers after `ANA_RX_CAL2` are outside the range, so the analog RX direct-control block is only partially covered.


### chunk_bb02ede8b887_0029 lines 69403-71793

# Chunk Research: chunk_bb02ede8b887_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 69403-71793

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR0 lane register fields. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or inline helpers.

The range starts in the middle of `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`, with only the final two mask definitions visible. It then covers the end of lane 1 analog RX field definitions, nearly all of lane 2 digital/analog field definitions in this region, and ends at the first shift macro of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`. The interior is dominated by lane 2 definitions.

Visible register-comment blocks total 210: 7 for `LANE1`, 200 for `LANE2`, and 3 for `LANE3`. The chunk has 2,181 visible `#define` lines: 1,090 `__SHIFT` macros and 1,091 `_MASK` macros. The one-count mismatch is caused by the range boundaries: it begins with two mask-only lane 1 definitions and ends after one lane 3 shift-only definition.

## APIs And Data Defined

The public API surface is a generated macro namespace. Each field normally has two constants:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit position for extracting or encoding a field.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask, usually a 16-bit value with an `L` suffix.

The visible lane 1 tail includes analog RX calibration and measurement controls:

- `DPCSSYS_CR0_LANE1_ANA_RX_CAL2` final masks for calibration mux override and reserved bits.
- RX ATB/reference measurement groups: `ANA_RX_ATB_REGREF`, `ANA_RX_ATB_MEAS1`, `ANA_RX_ATB_MEAS2`, and `ANA_RX_ATB_MEAS3`.
- RX analog tuning groups: `ANA_RX_VDAC_RANGE`, `ANA_RX_CDR_VREG`, and `ANA_RX_VREG_CTRL`.

The visible lane 2 material is the main body of this chunk. It includes:

- Digital ASIC override inputs/outputs for lane, TX, RX, EQ, CDR/VCO, OCLA, and ASIC-facing status: `DIG_ASIC_LANE_OVRD_IN`, `DIG_ASIC_TX_OVRD_IN_0..5`, `DIG_ASIC_TX_OVRD_OUT*`, `DIG_ASIC_RX_OVRD_IN_0..6`, `DIG_ASIC_RX_OVRD_EQ_IN_*`, `DIG_ASIC_RX_OVRD_OUT_0`, `DIG_ASIC_*_ASIC_IN*`, and `DIG_ASIC_*_ASIC_OUT*`.
- TX power and timing controls: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0..5`, DCC DAC control/range/select/ack/address, `DIG_TX_CLK_ALIGN_TX_CTL_0`, and `DIG_TX_LBERT_CTL`.
- RX power, VCO calibration, CDR, DPLL, adaptation, status, and test controls: `DIG_RX_PWRCTL_RX_PSTATE_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_DPLL_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_STAT_*`, `DIG_RX_LBERT_*`, and MPHY RX controls.
- Digital-to-analog override outputs for TX, RX, VCO, DAC, slicer, IQ/phase, status, term-code, MPHY, signal-detect, and DCC DAC paths: `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `DIG_ANA_STATUS_*`, `DIG_ANA_MPHY_*`, and `DIG_ANA_SIGDET_*`.
- Lane 2 analog TX controls: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1/2`, `ANA_TX_DCC_*`, `ANA_TX_TERM_CODE*`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1/2`, `ANA_TX_SEL_MUX`, `ANA_TX_VREG_CTRL`, and reserved TX groups.
- Lane 2 analog RX controls: `ANA_RX_CLK_1/2`, `ANA_RX_CDR_DES`, `ANA_RX_SLC_CTRL`, `ANA_RX_PWR_CTRL1/2`, `ANA_RX_SQ`, `ANA_RX_CAL1/2`, `ANA_RX_ATB_*`, `ANA_RX_VDAC_RANGE`, `ANA_RX_CDR_VREG`, and `ANA_RX_VREG_CTRL`.

The lane 3 start includes the complete `DPCSSYS_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN` and `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_0` field definitions, plus only `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1__NYQUIST_DATA__SHIFT`.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed through compile-time token-pasting and register-field helper macros elsewhere in the AMD display driver.

The typical consuming flow is:

1. A DCN 4.1.0 display source includes `dcn_4_1_0_sh_mask.h` with a matching offset/address header.
2. Register table macros paste a register and field name into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
3. MMIO read/modify/write helpers use the shift and mask to pack, update, or extract bitfields for hardware registers.
4. The resulting values affect DisplayPort/PHY lane bring-up, power state transitions, training/debug override paths, calibration, adaptation, and analog measurement.

Because this is data-only preprocessor content, it has no direct branches, loops, error paths, allocation, locking, or IO. Its behavioral impact is indirect through consumers that use the constants for MMIO programming.

## State And Data Effects

The chunk itself has no mutable state. Its constants describe hardware register layout for DPCSSYS CR0 lane fields.

Consumer-visible hardware state includes:

- Lane override state for TX/RX enable, request, P-state, data enable, loopback, inversion, low-power detect, DC coupling, HDMI mode, beacon, async driver, and PLL/MPLL-related selectors.
- TX equalization and drive state, including pre/main/post cursor fields, termination code fields, DCC DAC settings, and TX power-up timing.
- RX power, squelch, termination, CDR/VCO calibration, DPLL bounds, adaptation configuration, DAC/slicer settings, DFE taps, CTLE/VGA/ATT status, and sampled-statistics counters.
- Digital-to-analog bridge state used to override or observe analog TX/RX controls and status.
- Analog measurement/test bus state through ATB, VDAC, IQ/phase, regulator, and calibration mux fields.

Many fields are paired override-enable/value fields. For example, a field named like `*_OVRD_EN`, `OVRD_*`, or `*_REG` generally represents an override gate or override data value. Misprogramming either side can leave hardware using firmware/ASIC defaults, force a debug value unexpectedly, or make later training/adaptation reads misleading.

## Dependencies

- This file is protected by the global `_dcn_4_1_0_SH_MASK_HEADER` include guard opened near the top of `dcn_4_1_0_sh_mask.h`; this chunk is only a middle slice and is not a standalone header.
- Consumers need the matching DCN 4.1.0 offset/address definitions for the same register names. This chunk supplies field positions and masks, not register addresses.
- The macros are intended for AMD display register helpers that combine an MMIO address with a field mask and shift, commonly via generated register-list tables and read/modify/write helpers.
- Field semantics depend on the DCN 4.1.0 DPCSSYS hardware specification or generator database. The header exposes names and bit layout but not value enumerations, reset values, timing constraints, or safe sequencing requirements.
- Neighbor lane definitions are structurally related. Lane 1, lane 2, and lane 3 blocks repeat many names with only the lane number changed, so consumers or generator checks may compare these blocks for consistency.

## Risks And Invariants

- The core invariant is exact generated bit layout. A wrong shift or mask can silently read or write the wrong hardware bits while still compiling cleanly.
- Shift/mask pairs must remain synchronized. Most fields have both definitions in this chunk, but boundary fields do not: lane 1 `ANA_RX_CAL2` begins before the chunk, and lane 3 `DIG_ASIC_TX_OVRD_IN_1` continues after it.
- Reserved and `NC*` fields are still part of the mask namespace. Consumers should avoid treating them as ordinary programmable features unless the hardware contract explicitly allows it.
- Repeated lane blocks invite copy/paste or generation drift. A lane number mismatch in a macro name would compile only if a matching token exists, but a copied numeric field layout could still be wrong for a specific lane revision.
- Many registers are 16-bit-shaped masks in this region. Update helpers must preserve unrelated bits when changing a single field, especially where reserved high bits such as `RESERVED_15_8`, `NC15_8`, or `RESERVED_15_15` are present.
- Override controls are high-risk debug/test surfaces. Forcing TX/RX power, CDR, EQ, DAC, slicer, or VCO fields at the wrong time can destabilize link training, lane detection, or analog calibration.
- The generated ordering is useful for auditability but should not be treated as executable sequencing. Real sequencing requirements live in the driver code and hardware spec, not in this macro order.

## Unresolved Cross-Chunk References

- Lines before 69403 contain the first part of `DPCSSYS_CR0_LANE1_ANA_RX_CAL2`, including the shift definitions and earlier masks for `AFE_PD_EQ_OFFSET`, `NC1_1`, and `CAL_MUXA_SEL_REG`.
- Lines after 71793 contain the rest of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`, including the remaining shift fields and all masks, followed by later lane 3 register groups.
- The matching DCN 4.1.0 offset header is outside this chunk, so absolute register addresses and base indexes cannot be resolved here.
- The actual driver call sites that program these DPCSSYS lane fields are outside this chunk. This report infers behavior from generated field names and visible bit layouts, not from runtime code paths.
- Value encodings for fields such as P-state, rate, width, EQ cursor settings, VCO calibration, DPLL bounds, DFE taps, ATB muxes, and DAC controls are not defined in this slice.


### chunk_bb93c620c309_0030 lines 71794-74207

# Chunk Research: chunk_bb93c620c309_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 71794-74207

## Scope

This chunk is a generated-style register bitfield mask/shift slice for AMD DCN 4.1.0 display hardware. It contains only preprocessor definitions and register-name comments. There are no C functions, types, storage objects, or executable control-flow constructs in this range.

The visible macros map register fields to two exported constants per field:

- `...__<FIELD>__SHIFT`: bit offset within the register.
- `...__<FIELD>_MASK`: bit mask for extracting or composing that field.

## APIs And Exports

The public surface of this chunk is the set of `#define` constants consumed by AMDGPU/DCN register access helpers elsewhere in the driver. The chunk covers these hardware register groups:

- Tail of lane 3 ASIC TX override input register `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`, then lane 3 ASIC TX/RX override and ASIC-facing input/output registers through `TX_OVRD_IN_5` and `TX_OVRD_OUT_1`.
- Lane 3 TX power-control registers for P-states `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timing and DCC DAC bank/control/address/ack fields.
- Lane 3 TX clock alignment, LBERT, RX status match/statistic/sample/counter/control registers.
- Lane 3 digital-to-analog TX override/status/equalization/DCC-DAC fields and lane 3 analog TX measurement, power, ATB, DCC, termination, mux, vreg, and reserved fields.
- RAW common (`DPCSSYS_CR0_RAWCMN`) control, MPLLA/MPLLB override, spread-spectrum control, MPLL state, calibration/status, OCLA, supervisor analog override, firmware/id-code, RTUNE, SRAM, power-gate, supply, vref, resistor, reference-range, and misc configuration fields.
- RAW lane 0 PCS/PMA/FSM/IRQ/TX/RX control fields, including PCS TX/RX override and PCS-facing state, ATE overrides, RX adaptation/equalization/phase calibration, FSM fast-state monitors, interrupt status/clear/mask registers, PMA lane/supply/TX/RX/MPHY fields, and TX/RX controller status.

All exports are simple compile-time constants. The chunk does not define register addresses; those are expected to live in the companion address header or another part of this same generated register family.

## Control Flow

There is no runtime control flow in this chunk. Logical hardware flows implied by the bitfields include:

- Override handshakes: many registers pair an override value bit or field with an `..._OVRD_EN` bit, implying callers must set both the desired value and the enable bit for the override to take effect.
- Request/acknowledge paths: TX/RX fields include `REQ`, `ACK`, `DETECT_RX_REQ`, `DETRX_RESULT`, `SHIFT_ACK`, DAC `ACK`, adaptation `ACK`, IRQ status, and IRQ clear fields.
- State-machine visibility: `DPCSSYS_CR0_RAWLANE0_DIG_FSM_*` exposes FSM override control, status monitor bits, fast-state shortcuts, calibration statuses, flags, lock state, DCC status, EQ update flags, and phase offset state.
- Power and clock sequencing: lane 3 TX P-state registers and RAW lane TX/RX control fields expose clock enable, reset, data enable, power-state, MPLL selection, MPLL state, and RX detection permissions.

The chunk itself does not enforce any ordering. Ordering requirements are implicit in the hardware programming sequences used by driver code outside this header.

## State And Data Model

The state represented here is hardware register state, not software-owned memory. Important state clusters visible in the range are:

- Lane 3 TX/RX datapath state: `PSTATE`, `RATE`, `WIDTH`, `MPLLB_SEL`, reset, disable, data enable, low-power detect, beacon, async data/enable, pre/main/post cursor, and detect-RX fields.
- Lane 3 analog TX state: reference generator, VCM hold, analog/word clocks, MPLLA/MPLLB clock enables, reset, serial enable, data rate, RX detect, equalization leg pull controls, pre/post EQ, termination, DCC calibration, VREG, ATB, and measurement controls.
- Lane 3 statistics and diagnostics: match masks/patterns, statistic sources, sample count, seven statistic counters, LBERT mode/pattern, OCLA selectors, and scope/status fields.
- RAW common shared PHY state: MPLLA/MPLLB dividers, bandwidth, SSC, fractional-N controls, calibration-disable overrides, RTUNE values for RX/TXDN/TXUP lanes 0-7, SRAM init status, power-gate/supply/resistor/reference override values, and ID codes.
- RAW lane 0 PHY/PCS state: TX/RX override values, PCS-facing TX/RX state, ATE and loopback controls, adaptation and equalization state, termination controls, PMA override/PMA-facing signals, FSM fast-state and interrupt state.

Reserved fields are explicitly defined as masks and shifts in many registers. Consumers should preserve reserved bits unless the hardware documentation says otherwise.

## Dependencies

This chunk depends on the surrounding AMDGPU register access infrastructure to be useful:

- C preprocessor inclusion of this header by DCN 4.1.0 register mapping code.
- Companion register-offset headers that provide base register addresses matching these `*_SHIFT` and `*_MASK` names.
- Driver helper macros/functions that combine masks and shifts for read-modify-write operations, such as the AMD display register programming helpers outside this file.
- Hardware documentation or generated register database consistency for field widths, reserved bits, override semantics, and valid enumerated values.

There are no local includes or direct references in this chunk because it is a macro-only generated header segment.

## Risks

- Boundary truncation risk: the chunk starts after the first field of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1` and ends before all masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`; any per-register analysis must merge adjacent chunks.
- Generated data correctness is critical. A single wrong mask or shift can corrupt unrelated hardware bits during read-modify-write operations.
- Field naming includes override-enable pairs with similar names. Using a value mask without setting its corresponding `..._OVRD_EN` bit may make writes ineffective; setting enable bits without valid values may force unintended PHY behavior.
- Several registers expose low-level PHY, MPLL, DCC, termination, RTUNE, and calibration controls. Misprogramming can affect link training, clocking, signal integrity, RX detection, or power sequencing.
- Reserved masks are present and sometimes cover most of a 16-bit register. Code that writes whole registers instead of masked fields risks changing reserved bits.
- Similar lane/register prefixes can be confused: this chunk transitions from `LANE3`-specific registers to `RAWCMN` common registers and then `RAWLANE0` registers. Callers must pair these masks with the correct register offsets.

## Unresolved Cross-Chunk References

- Lines before 71794 contain the start of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`, including `NYQUIST_DATA__SHIFT`; this chunk only includes the remaining shifts and masks for that register.
- The preceding chunk likely contains lane 2 analog RX fields and the beginning of lane 3 ASIC override input definitions, needed to describe the complete lane-to-lane progression.
- Lines after 74207 contain the remaining masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, including beacon, loopback, async-data, and reserved masks, plus subsequent RAW lane 0 ATE RX/MPLL loop registers.
- Companion address definitions are outside this line range, so this chunk cannot by itself map any mask/shift macro to an MMIO address.
- Higher-level driver call sites that use these constants are outside the chunk; sequencing rules and valid field values must be inferred from those consumers or hardware specs during merged-file research.


### chunk_c1d71a3c304b_0031 lines 74208-76622

# Chunk Research: chunk_c1d71a3c304b_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 74208-76622

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask register header. It contains preprocessor constants for `DPCSSYS_CR0_RAWLANE*` hardware register bitfields plus comment labels for register groups. There are no functions, structs, enums, variables, include directives, conditionals, or executable C statements in this range.

The visible API surface is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives a field start bit.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask.

The range contains 2,149 `#define` lines: 1,073 shift macros and 1,076 mask macros. The imbalance is caused by chunk boundaries: the range starts inside the mask half of a `RAWLANE0` ATE TX override register and ends inside the shift half of a `RAWLANE3` RX PCS input register.

## APIs And Data Defined

Major macro families visible in this chunk:

- `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_*`: tail of lane 0 PCS/ATE definitions, including ATE TX override masks, master MPLL loop enable fields, ATE RX override fields for LOS LFPS, LOS threshold, adapt/off-cancel continuous controls, VCO/reference load overrides, RX valid override output, and TX data/async/serial-loopback override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_PCS_XF_*`: full lane 1 PCS cross-interface block. It covers TX and RX override inputs, live PCS inputs/outputs, ACK/valid/FOM fields, RX TXPRE/TXMAIN/TXPOST direction fields, lane number, reserved registers, ATE overrides, RX equalization and phase-2 calibration controls, TX/RX termination controls, master MPLL loop fields, RX valid override output, and secondary TX override inputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_FSM_*`: lane 1 FSM/debug/calibration control fields. These include FSM jump/override/break controls, memory address and status monitors, fast RX/TX calibration shortcuts, continuous calibration/adaptation fast controls, fast flags, CR register/memory locks, TX DCC flags/status, OCLA controls, TX equalization update flag, common calibration RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_*`: lane 1 IRQ status, clear, and mask fields for RX reset/request/rate/P-state/adapt events, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback enable, DCC on-demand, TX reset, and TX request. Most single-event status/clear registers expose bit 0 plus reserved high bits; `IRQ_MASK` has multiple mask fields in one register.
- `DPCSSYS_CR0_RAWLANE1_DIG_PMA_XF_*`: lane 1 PMA cross-interface override/input/output fields for lane power/reset/request/rate/P-state/width, support controls, TX PMA signals, RX PMA signals, RTUNE, MPHY overrides, and RX adaptation PMA outputs.
- `DPCSSYS_CR0_RAWLANE1_DIG_TX_CTL_*` and `DPCSSYS_CR0_RAWLANE1_DIG_RX_CTL_*`: lane 1 control/status registers for TX FSM, TX clock, TX DCC continuous status, TX/RX OCLA, RX FSM enable/rate-change behavior, LOS mask count, RX data-enable override timing, off-cancel/adapt continuous status, and UPCS observation.
- `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_FSM_*`, `DPCSSYS_CR0_RAWLANE2_DIG_IRQ_CTL_*`, `DPCSSYS_CR0_RAWLANE2_DIG_PMA_XF_*`, `DPCSSYS_CR0_RAWLANE2_DIG_TX_CTL_*`, and `DPCSSYS_CR0_RAWLANE2_DIG_RX_CTL_*`: lane 2 repeats the same broad schema as lane 1, with the lane index changed. The visible register groups cover complete PCS, FSM, IRQ, PMA, TX control, RX control, ATE, MPLL loop, and secondary override definitions for lane 2.
- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*`: beginning of lane 3 PCS definitions. This chunk includes TX override/input/output, RX override inputs, VCO/reference load RX overrides, and the start of `RX_PCS_IN`; the remainder of lane 3 is outside the requested range.

## Control Flow

There is no runtime control flow. The preprocessor content in this range is unconditional: no `#if`, `#ifdef`, `#else`, `#endif`, `#include`, or `#undef` appears inside the requested lines.

The only ordering is generated register-map ordering. Each register comment is followed by shift definitions and then mask definitions. Consumer code supplies behavior by combining these macros with matching DCN 4.1.0 register offset macros and AMD display register read/modify/write helpers.

## State And Data Effects

This chunk has no direct state effects. It does not perform MMIO, allocate memory, lock, poll, or mutate driver-owned data.

The macros indirectly define how AMDGPU display code can read or write DPCSSYS CR0 raw-lane registers:

- PCS and PMA cross-interface fields describe override paths and live signal paths for TX/RX reset, request, P-state, LPD, width, rate, data enable, async data, valid, clock, ACK, and loopback signals.
- ATE fields provide manufacturing/test override values and enable bits for RX/TX reset/request, adaptation, data enable, LOS threshold/LFPS, VCO/reference load, TX beacon, TX boost, and term/equalization controls.
- IRQ status/clear/mask fields define the bit layout for handling lane events and acknowledging lane state changes.
- FSM fields expose calibration/debug controls that can force jumps, inspect state, lock control-register/memory access, or accelerate/bypass parts of RX/TX calibration sequencing.
- TX/RX control fields define enable, timing, observation, and status bit locations used by higher-level lane bring-up and link-management code.

Incorrect shift/mask values would generally compile cleanly but cause hardware register writes to touch the wrong bits at runtime.

## Dependencies

Visible and inferred dependencies:

- Matching register offset/address macros for the same `DPCSSYS_CR0_RAWLANE*` register names are outside this chunk, typically in the corresponding DCN 4.1.0 offset header.
- Runtime users depend on AMDGPU/DC register helper macros that pair `*_MASK` and `*__SHIFT` constants with MMIO offsets.
- Semantic correctness depends on the external AMD hardware register database or generator that produced this header. This slice cannot independently validate silicon bit assignments.
- The macro namespace is global after inclusion. It assumes translation units do not include incompatible ASIC shift/mask headers with colliding register field macro names.
- RAWLANE1 and RAWLANE2 are mechanically repeated instance schemas; consumer code must select the matching lane instance and offset table because this header does not provide an indexed abstraction.

## Risks And Invariants

- Boundary risk: the chunk starts at line 74208 inside `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, after the register comment and shift definitions. Only the final masks for that register are visible.
- Boundary risk: the chunk ends at line 76622 inside `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN`, before the remaining shifts and all masks for that register.
- Shift/mask pairs must stay synchronized. A correct-looking macro name with a wrong shift or mask can silently misprogram a lane register.
- Override registers commonly encode value plus `*_OVRD_EN` or `*_ATE_OVRD_EN` pairs. Enabling an override with a stale value, or writing a value without its enable bit, can leave lane control in an unexpected state.
- IRQ clear/status names do not encode write-one-to-clear versus read-only behavior. Consumer code must follow hardware semantics from driver code or register documentation.
- FSM fast/skip and override fields can alter calibration sequencing and lane stability. The header only exposes bit positions; it does not document safe ordering.
- Many registers reserve high bits, often with explicit `RESERVED_*` masks. Callers should use named masks and preserve reserved bits during read/modify/write operations.
- Repeated RAWLANE1/RAWLANE2 schemas create mechanical-edit risk: a lane-index typo or accidental divergence would be difficult to spot by visual inspection.
- Integer masks use the `L` suffix and represent 16-bit register fields. Consumers should combine them with appropriately sized unsigned register values.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier register families, and the start of the lane 0 PCS/ATE TX override register are outside this chunk.
- Full RAWLANE0 definitions precede this range; this chunk only includes the tail of lane 0 PCS/ATE coverage.
- RAWLANE3 continues after this range, including the rest of `RX_PCS_IN` and subsequent lane 3 PCS/FSM/IRQ/PMA/control groups.
- Matching register offset definitions and any generated register-list tables are outside this slice.
- Runtime sequencing for IRQ handling, firmware/FSM overrides, ATE use, PMA/PCS handshakes, calibration fast paths, loopback, and lane bring-up is defined by consumer C code or hardware documentation, not by this header chunk.


### chunk_298a7dd7b22d_0032 lines 76623-79091

# Chunk Research: chunk_298a7dd7b22d_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Line range: 76623-79091

## Scope

This chunk is a generated AMD DCN 4.1.0 ASIC register bitfield header fragment. It exports C preprocessor constants for register field shifts and masks, not functions, types, or runtime code. The visible API surface is therefore the macro namespace consumed by AMDGPU/DC display register access helpers that compose, mask, shift, read, or write MMIO register fields.

The range starts in the middle of the `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN` register definition and ends at the close of `DPCSSYS_CR0_RAWAONLANE2_DIG_TX_DCC_CONT`. Adjacent chunks are required to see the complete surrounding source file, include guards, address constants, and the continuation after line 79091.

## Exported Macro APIs

The chunk exports `__SHIFT` and `_MASK` macro pairs for these hardware register families:

- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*` from lines 76623-76806 and 77401-77543. These cover lane 3 PCS transfer-interface RX/TX inputs, outputs, ATE overrides, PLL loop controls, lane numbering, RX adaptation status/FOM, EQ overrides, termination controls, PH2 calibration, valid/ack fields, and loopback/data enable controls.
- `DPCSSYS_CR0_RAWLANE3_DIG_FSM_*` from lines 76807-77016. These cover FSM override command fields, state/status monitors, fast calibration/adaptation flags, common calibration status, TX DCC flags/status, OCLA fields, TX EQ update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE3_DIG_IRQ_CTL_*` from lines 77017-77178. These define interrupt status, clear, and mask fields for RX reset/request/rate/pstate/adapt events, PH2 calibration events, lane mode and loopback events, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_*`, `TX_CTL_*`, and `RX_CTL_*` from lines 77179-77400. These expose PMA override and PMA input fields, supervisor controls, MPHY overrides, RX adaptation overrides, TX/RX FSM controls, clock controls, LOS/data-enable overrides, continuous adaptation status, and OCLA observability fields.
- `DPCSSYS_CR0_RAWAONLANE0_DIG_*`, `DPCSSYS_CR0_RAWAONLANE1_DIG_*`, and the beginning of `DPCSSYS_CR0_RAWAONLANE2_DIG_*` from lines 77544-79091. These repeat always-on lane debug/calibration/status surfaces for lanes 0, 1, and 2: AFE offsets, DFE offsets and reference levels, RX phase adjust, MPLLA/MPLLB tuning and disable, init/power status, RX adaptation controls/results, fast flags, common-calibration status, TX/RX disable overrides, LOS/signal-detect filters, PMA squelch/vref/termination overrides, signal-detect calibration codes, DCC calibration code banks, TX DCC bank address/data/control, firmware configuration fields, lane transceiver mode fields, RX signal-detect config, and TX/RX DCC bypass controls.

Each macro follows the file's generated convention:

- `REGISTER__FIELD__SHIFT` gives the right-shift amount for extracting or inserting `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask, generally using `L` suffixed constants.
- Reserved fields are explicitly named, so consumers can preserve or avoid touching undefined bits.

## Control Flow

There is no executable control flow in this chunk. Control effects are indirect: driver code elsewhere can use these macros with register helper macros to build read-modify-write operations, poll status bits, clear interrupts, or program hardware override paths.

The hardware-oriented flow implied by the register groups is:

1. PCS/PMA/FSM control fields define lane request, reset, rate, width, pstate, low-power detect, adaptation, PLL, DCC, and termination state.
2. Status and monitor fields expose ACK, adaptation completion/FOM, FSM state, calibration done/init bits, signal detect, squelch, DCC codes, and interrupt state.
3. Override fields provide test, firmware, or bring-up paths that can force values for reset/request, RX/TX disable, EQ, termination, PLL, lane mode, signal detect, loopback, and data enable.
4. Clear and mask fields around interrupt groups define the register-level contract for acknowledging or suppressing hardware events.

## State Model

The macros describe persistent hardware register state, not C storage. Important state categories visible in the chunk include:

- Lane 3 PCS RX/TX state: request/reset handshakes, RX ACK and adaptation ACK/FOM, RX/TX pre/main/post directions, lane number, PH2 calibration, valid indication, and ATE/override values.
- Lane 3 FSM state: manual override/jump controls, command start/break, memory address monitor, state/ready/ALU/wait/mask monitor bits, fast-path calibration flags, common calibration status, TX DCC status, OCLA observability, and RX IQ phase offset.
- Lane 3 interrupt state: per-event status bits, clear bits, and mask bits for RX, TX, lane mode, loopback, PH2 calibration, adaptation, and DCC events.
- Lane 3 PMA state: PMA override outputs and inputs for TX/RX data enable, reset/request, rate/width/pstate/LPD, PLL state/selection, analog boost, loopback, RX validity, supervisor controls, MPHY controls, and RX adaptation overrides.
- Always-on lane state for lanes 0, 1, and 2: analog adaptation codes, DFE tap/VDAC offsets, slicer control, phase adjustment, coarse PLL tune, fast flags, calibration status, TX/RX disable, LOS masking, signal-detect filtering/calibration, PMA squelch/vref/termination overrides, firmware configuration, lane mode, DCC memory bank access, and TX/RX DCC bypass controls.

Most fields are 16-bit register slices. Many registers are pure single-field `DATA`, `ADDR`, or `EN` layouts, while others pack multiple 1-bit enable/value pairs into one register.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- Address/name macros for the same registers are expected elsewhere in `dcn_4_1_0_sh_mask.h` or companion address headers; this chunk only provides field positions and masks.
- AMDGPU/DC register access macros or helpers are expected to combine these `_MASK` and `__SHIFT` symbols with MMIO reads/writes.
- The semantic correctness of these values depends on the DCN 4.1.0 register specification or generator input. There are no local assertions tying masks to shifts.
- The repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` layouts imply a generated per-lane hardware schema; driver code may rely on consistent naming and bit positions across lanes.

## Risks

- Because this is generated hardware ABI data, a wrong shift or mask can silently program the wrong hardware bit and affect display link training, lane calibration, interrupts, power state, or test/override behavior.
- Reserved-bit masks are exposed next to active fields. Callers must avoid writing reserved fields unless the register protocol explicitly requires preserving or setting them.
- Many override registers pair a value bit/field with a separate enable bit. Programming a value without the matching enable, or leaving an enable set after testing, can force lane behavior unexpectedly.
- Interrupt groups include status, clear, and mask registers with similar names. Confusing a clear bit with a status or mask bit could drop events or leave interrupts stuck.
- DCC bank address/data/control fields expose indirect calibration storage access. Incorrect sequencing outside this header could corrupt calibration data.
- The chunk boundary starts after the initial `REQ`, `RATE`, `WIDTH`, and `PSTATE` shift definitions for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN`; consumers need the previous chunk for the full register definition.

## Unresolved Cross-Chunk References

- Lines before 76623 contain the beginning of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_PCS_IN` and preceding RX override register definitions. The current chunk only shows that register from `LPD` onward.
- Lines after 79091 continue `DPCSSYS_CR0_RAWAONLANE2_DIG_*`, starting with additional lane 2 registers such as MPLL background/control and signal-detect/firmware/lane-mode surfaces visible immediately after the requested range.
- The merged per-file report should reconcile this chunk with earlier/later lane blocks to determine whether lane 0/1/2/3 register sets are complete and structurally identical.
- The actual include guard, generation provenance, base register offsets, and any `#include` dependencies are outside this chunk.


### chunk_6627c3d3445f_0033 lines 79092-81535

# Chunk Research: chunk_6627c3d3445f_0033

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 79092-81535

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants only: 300 commented register blocks, each followed by `#define` entries for bit-field `__SHIFT` positions and corresponding `_MASK` values. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The chunk starts in the middle/end of the `DPCSSYS_CR0_RAWAONLANE2` family, covers all visible `DPCSSYS_CR0_RAWAONLANE3` and `DPCSSYS_CR0_RAWAONLANEX` per-lane field masks, then moves into `DPCSSYS_CR0_SUPX` digital/analog supervisor and MPLL control masks. It ends at `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT0`; the next register block begins outside this chunk.

## API Surface

The exported API is the macro namespace consumed by DRM DCN register programming code. Each macro name follows:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

Visible register families:

- `DPCSSYS_CR0_RAWAONLANE2_DIG_*`: tail of lane 2 signal-detect, firmware, lane transceiver mode, RX signal-detect config, TX DCC config, and TX/RX DCC bypass fields.
- `DPCSSYS_CR0_RAWAONLANE3_DIG_*`: lane 3 AFE/RX adaptation, DFE, phase adjust, MPLL coarse tune, power-up status, fast calibration flags, common calibration status, TX/RX override, signal-detect calibration, DCC calibration code, firmware config, transceiver mode, and DCC fields.
- `DPCSSYS_CR0_RAWAONLANEX_DIG_*`: lane-template or indexed-lane equivalents of the lane 3 fields, with matching field layouts for generic lane programming paths.
- `DPCSSYS_CR0_SUPX_DIG_*`: supervisor digital fields for ID code, refclk override/input, MPLLA/MPLLB override and ASIC input paths, divider/HDMI clocks, PLL charge-pump fields, supervisor override/output state, level controls, bandgap, power-control status, spread-spectrum clock generation, clock/reset timing, and RTUNE.
- `DPCSSYS_CR0_SUPX_ANA_*`: supervisor analog controls for prescaler, RTUNE, bandgap, VREF generation, pre-regulators, MPLL A/B miscellaneous controls, override controls, ATB routing, VREG controls, output clock controls, lock controls, PLL charge-pump/loop tuning, and PMIX controls.

Callers are expected to combine these constants with register access helpers elsewhere, usually by shifting field values by `__SHIFT` and masking with `_MASK`, or by using AMD macro helpers that consume `REG_FIELD`-style names.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. A caller selects a hardware register macro from an address header and a field macro from this shift/mask header.
2. The caller packs or extracts field values using the declared shift and mask.
3. Hardware-visible behavior happens only when other code performs MMIO/SMU/register writes using these constants.

The chunk implies control domains but does not implement them: RX adaptation and calibration sequencing, signal detection, TX/RX DCC, MPLL A/B power and lock sequencing, clock/reset power-up timers, spread-spectrum programming, and RTUNE calibration.

## State Represented

The macros describe hardware register state fields, mostly 16-bit masks (`0xFFFFL`, `0xFF00L`, `0x0001L`, etc.). Important state groups visible in this chunk:

- Lane signal-detect and DCC state: `SIGDET_OUT_OVRD`, `SIGDET_OUT_IN`, `RX_SIGDET_CONFIG`, `RX_SIGDET_CAL`, `RX_SIGDET_HF_CODE`, `RX_SIGDET_LF_CODE`, `TX_RX_DCC`, `TX_RX_DCC_BYP_AC_CAP_IN`, `TX_DCC_BANK_ADDR/DATA/CONT`.
- Lane adaptation and equalization state: `RX_ADPT_*`, DFE tap/ref-level/VDAC offset fields, `RX_PHSADJ_*`, `RX_IQ_PHASE_ADJUST`, `RX_ADAPT_DONE`, `FAST_FLAGS`, and `FAST_FLAGS_2`.
- Lane power/status state: `INIT_PWRUP_DONE`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, `MPLL_DISABLE`, `MPLL_BG_CTL`, `LANE_XCVR_MODE_*`.
- Supervisor clock and PLL state: refclk override/input, MPLLA/MPLLB override input and ASIC input fields, divider and HDMI clock controls, SSC peak/stepsize/spread-type fields, MPLL power-control override/status/timer/calibration/DAC fields.
- Analog tuning state: prescaler and RTUNE analog controls, bandgap/VREF/pre-regulator controls, MPLLAB override and control fields for charge pump, loop, VREG, output clock, lock, PLL, and PMIX.
- Calibration and termination state: RTUNE config/status/set/stat fields for RX, TXDN, and TXUP, plus clock/reset power-up timer fields for bandgap and reference regulator sequencing.

Reserved bit fields are explicitly included throughout. These are part of the register layout contract and should generally be preserved or masked according to the generated definitions rather than repurposed by driver code.

## Dependencies

Direct dependencies are preprocessor-only:

- The register address/header counterpart for `dcn_4_1_0` must define the base register names used with these masks.
- AMD DC register helper macros/functions elsewhere depend on consistent naming between address, shift, and mask headers.
- Consumers depend on C preprocessor semantics and integer constants with `L` suffixes; no includes are required inside this chunk.

Semantic dependencies are hardware-facing:

- `RAWAONLANE3` and `RAWAONLANEX` layouts mirror one another for many fields, so generic lane code may depend on field compatibility between concrete lane 3 and template/indexed lane definitions.
- MPLLA and MPLLB supervisor fields are nearly paired; PLL setup code likely expects symmetric fields for A/B clock sources.
- Analog and digital fields are split across `SUPX_DIG_*` and `SUPX_ANA_*`; correct hardware programming may require coordinated writes outside this header.

## Risks

- Because this is a generated mask header, manual edits are high risk. A one-bit shift/mask error can silently misprogram hardware registers.
- Many fields control PLLs, clocks, bandgap/reference generation, RTUNE, signal detect, and RX/TX calibration. Incorrect use can cause display link bring-up failures, unstable clocks, failed signal detection, or bad equalization.
- The repeated `RAWAONLANE3` and `RAWAONLANEX` blocks make copy/paste or generation drift a realistic risk. Any divergence should be checked against the hardware register source, not inferred from local naming alone.
- Reserved fields are named and masked. Callers that write full register values without preserving reserved bits may affect undocumented hardware behavior.
- Some field names expose likely generated typos or vendor spellings, such as `RX_SIGDEF_HF_*`, `TRESH`, `FITER`, and `SUFFLER`. These names are API-stable once generated; correcting spelling locally would break consumers.
- The line window begins after earlier lane 2 definitions and ends before the full RTUNE counter sequence completes, so this report cannot validate family completeness.

## Unresolved Cross-Chunk References

- Earlier chunks are needed for the beginning of `DPCSSYS_CR0_RAWAONLANE2_DIG_*`; this chunk only contains the tail starting at `MPLL_BG_CTL`.
- Earlier chunks likely contain `RAWAONLANE0`, `RAWAONLANE1`, and most of `RAWAONLANE2`; those are needed to confirm lane-to-lane layout symmetry.
- Later chunks are needed for `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1`, `RTUNE_TX_CAL_CODE`, and subsequent supervisor fields visible immediately after this line range.
- Address definitions for these registers are outside this `*_sh_mask.h` chunk, so offset/address validation is unresolved here.
- Runtime users of these macros are outside this header; this chunk alone cannot identify which fields are read-only, write-only, write-one-to-clear, or sequencing-sensitive beyond what field names imply.


### chunk_ed0115765eb3_0034 lines 81536-83926

# Chunk Research: chunk_ed0115765eb3_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 81536-83926

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask header. It contains `#define` constants for DPCS/DPCSSYS CR0 SUPX and LANEX bitfields. There are no functions, structs, enums, inline helpers, include directives, or executable statements in this range.

The requested range contains 2,391 visible macro definitions: 1,099 `__SHIFT` macros and 1,092 `_MASK` macros, grouped under 211 register-comment blocks. The shift/mask count mismatch is caused by a chunk boundary split: the chunk starts with a complete `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1` block, but ends after only two shift definitions for `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`; that register's remaining shifts and masks continue after line 83926.

## APIs And Data Defined

The public API is the generated bitfield macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted mask value, usually with an `L` suffix.
- Register and field tokens are consumed by AMD display register helpers through token pasting, so exact names are part of the compile-time API.

Major SUPX/common analog groups:

- RTUNE timing and calibration fields: `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1` and `DPCSSYS_CR0_SUPX_DIG_RTUNE_TX_CAL_CODE`.
- MPLL A/B analog override outputs: `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLA_OVRD_OUT_0..2`, `DPCSSYS_CR0_SUPX_DIG_ANA_MPLLB_OVRD_OUT_0..2`, and PMIX override registers.
- Common RTUNE, analog status, bandgap, async reset, fast-start, and reference-VREG override fields.

Major LANEX digital ASIC override/status groups:

- Lane, TX, RX, and equalizer override inputs and outputs: `DPCSSYS_CR0_LANEX_DIG_ASIC_LANE_OVRD_IN`, `TX_OVRD_IN_0..5`, `RX_OVRD_IN_0..6`, `RX_OVRD_EQ_IN_0..1`, and `RX_OVRD_OUT_0`.
- Lane/TX/RX ASIC-observed inputs and outputs: `LANE_ASIC_IN`, `TX_ASIC_IN_0..2`, `TX_ASIC_OUT`, `RX_ASIC_IN_0..1`, `RX_EQ_ASIC_IN_0..1`, `RX_CDR_VCO_ASIC_IN_0..1`, and `RX_ASIC_OUT_0`.
- OCLA observability and test-related fields.

Major LANEX digital power, calibration, and adaptation groups:

- TX P-state and power-up timing registers: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0..5`, plus DCC DAC bank, control, range, select, ack, and address fields.
- RX P-state and power-up timing registers: `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, and `RX_PWRUP_TIME_1..3`.
- RX VCO calibration control, timing, and status: `RX_VCOCAL_RX_VCO_CAL_CTRL_0..2`, `RX_VCO_CAL_TIME_0..1`, and `RX_VCO_STAT_0..2`.
- RX CDR/DPLL controls and status: `RX_CDR_CDR_CTL_0..4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and `RX_DPLL_FREQ_BOUND_0..1`.
- RX adaptation control and status: `RX_ADPTCTL_ADPT_CFG_0..9`, `RST_ADPT_CFG`, ATT/VGA/CTLE/DFE status fields, VDAC offsets, slicer controls, error levels, adaptation reset, DAC control selects, and CR bank address/data.
- RX statistics/match-control registers: load value, data mask, match controls, stat controls, sample count, stat counters, clock control, and stat stop.
- MPHY low-speed/PWM controls and analog PWM clock stability counter.

Major LANEX analog override and measurement groups:

- Digital-to-analog override outputs for TX, TX termination, TX EQ, RX control, RX power, RX VCO, RX calibration, RX DAC control/select, RX AFE ATT/VGA/CTLE, scope, slicers, IQ phase/sense, calibration DAC, signal-change enables, phase-adjust clock, analog status, MPHY, SIGDET, and TX DCC DAC controls.
- Native analog TX controls: override measurement, power override, alternate bus, ATB1/ATB2 measurement, DCC DAC/control, termination code/control, override clock, miscellaneous controls, select mux, VREG control, and reserved registers.
- Native analog RX controls: clock controls, CDR/deserializer, slicer control, power controls, signal quality, calibration, ATB/reference/measurement registers, and the opening shifts for RX VDAC range.

## Control Flow

There is no direct runtime control flow in this chunk. It provides compile-time constants used by runtime code that reads, writes, or updates DPCS/DPCSSYS registers.

The typical consuming flow is:

1. DCN 4.1.0 display or DMUB code includes `dcn_4_1_0_sh_mask.h` and the matching generated offset header.
2. Register helper macros combine an offset macro such as `ixDPCSSYS_CR0_SUPX_DIG_ANA_MPLLA_OVRD_OUT_0` or `ixDPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` with matching field `__SHIFT` and `_MASK` macros from this file.
3. Runtime code performs indexed DPCS register reads, writes, updates, polling, or decode operations.
4. Hardware state changes or is observed for PHY PLLs, lane overrides, transmitter/receiver power sequencing, VCO/CDR/DPLL calibration, receiver adaptation, statistics collection, MPHY behavior, analog overrides, and analog test-bus measurement.

Bad constants in this chunk can therefore affect runtime behavior even though no C branch or call appears here. A wrong shift/mask can make consumers program the wrong analog override bit, poll the wrong status bit, select a wrong DAC/ATB path, or misinterpret calibration/adaptation results.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Consumer writes can affect RTUNE timings, MPLL A/B enables/resets/calibration/standby, bandgap/reference-VREG behavior, lane loopback/JTAG overrides, TX/RX power states, power-up delays, DCC DAC settings, RX VCO/CDR/DPLL controls, adaptation resets/configuration, MPHY low-speed controls, and many analog override enables.
- Consumer reads can observe RTUNE/analog status, lane/TX/RX ASIC signals, RX VCO calibration status, CDR/DPLL status, adaptation status, stat counters, analog status bits, and ATB measurement state.
- Many fields are single-bit enables, overrides, resets, or status flags; others are packed values such as calibration codes, DAC values, VDAC offsets, DFE taps, ATT/VGA/CTLE values, timing counters, and select fields.
- Masks are already shifted into register position. Consumers should not treat `_MASK` values as unshifted field widths.
- Most visible masks are 16-bit-style values such as `0x0001L`, `0x00F0L`, or `0xFF00L`; this reflects the DPCS indexed register field layout in this region, not a C integer-width limit.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; it supplies the register offsets and base/index metadata for this generated shift/mask contract.
- Direct include evidence in this tree includes `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, which includes `dcn/dcn_4_1_0_sh_mask.h`.
- DPCS/DPCSSYS register offsets with the same register names are also visible in generated `dpcs_*_offset.h` headers, reinforcing that this chunk's `DPCSSYS_CR0_*` macros are indexed DPCS register fields rather than ordinary function-local constants.
- Consumers depend on AMD display register access/update helpers that paste register and field tokens into exact `*_MASK` and `*__SHIFT` identifiers.
- Field-level legal values, sequencing requirements, reset timing, and read/write side effects are not encoded in this header; they depend on DCN 4.1.0 hardware documentation and the runtime PHY/link/display code that uses these macros.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. Numeric changes can compile cleanly while corrupting low-level display PHY programming.
- Shift/mask pairs must remain aligned. For example, bitfield masks such as `0x3F80L`, `0x007CL`, and `0xFE00L` must match their documented shifts and widths.
- Prefixes encode block and lane scope. Confusing `SUPX` with `LANEX`, TX with RX, or MPLLA with MPLLB would produce valid-looking macros that target the wrong hardware field.
- Override-enable fields and override-value fields are commonly adjacent. Consumers must preserve the intended relationship between an `OVRD`/`OVERRIDE` enable bit and the value bitfield it gates.
- Status fields and control fields share similar names across ASIC, digital, and analog groups. Cross-copying between `_OVRD_IN`, `_ASIC_IN`, `_OVRD_OUT`, and native analog registers is high risk.
- Power-state, reset, calibration, and PLL/CDR/DPLL fields are sequencing-sensitive. This header provides bit positions only; it does not describe safe order, delay, polling, or clear-on-read behavior.
- Repetition across P-states, adaptation config registers, stat counters, and TX/RX analog blocks is intentional generated duplication. Deduplication or hand refactoring would break token-pasted consumers.
- The requested range is not independently complete because the last `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE` register is split across the line boundary.

## Unresolved Cross-Chunk References

- The previous chunk contains the earlier RTUNE/SUPX definitions immediately before `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1`, including `RTUNE_TXDN_STAT`, `RTUNE_TXUP_STAT`, and `RTUNE_CONFIG_CNT0`.
- The next chunk continues `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE` with remaining shifts and all masks, then continues into `DPCSSYS_CR0_LANEX_ANA_RX_CDR_VREG` and later register blocks.
- The matching offsets, base indexes, and address-space details are outside this chunk in `dcn_4_1_0_offset.h` and related generated DPCS offset headers.
- Runtime call sites that decide when to program these PHY, PLL, adaptation, calibration, statistics, and ATB fields are outside this generated header.
- The authoritative generator or register database for DCN 4.1.0 is not visible in this chunk, so intentional reserved fields, `NC*` fields, duplicate layouts, and hardware-specific gaps cannot be independently validated here.


### chunk_c8056c905503_0035 lines 83927-86341

# Chunk Research: chunk_c8056c905503_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 83927-86341

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask register-field header. It contains C preprocessor symbols for DPCSSYS CR0 and CR1 PHY/display-port controller fields, not executable code.

The requested range starts in the middle of `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`: the `DATA_VDAC_RANGE` and `PHASE_VDAC_RANGE` shift macros are on lines 83925-83926 immediately before this chunk, while their masks are visible at lines 83931-83932. It then covers CR0 raw lane X PCS/FSM/IRQ/PMA/TX/RX/ATE field definitions, crosses the generated `addressBlock: dpcssys_cr1_rdpcstxcrind` marker at line 85052, and continues through CR1 supervisor digital/analog MPLL, clock reset, and RTUNE field definitions. The range ends cleanly at the last mask for `DPCSSYS_CR1_SUP_DIG_RTUNE_CONFIG_CNT1`; the next register group, `DPCSSYS_CR1_SUP_DIG_RTUNE_TX_CAL_CODE`, starts at line 86342 outside this chunk.

There are no structs, functions, enums, typedefs, inline helpers, or include directives in this range. The chunk has 2,415 source lines, with 2,164 `#define` directives and 249 comment header lines.

## APIs And Data Defined

The public API surface is the generated preprocessor namespace for bitfield shifts and masks. Each visible register group has symbols shaped like:

- `DPCSSYS_CR*_...__FIELD__SHIFT`
- `DPCSSYS_CR*_...__FIELD_MASK`

These macros are compile-time constants used by AMD register-access helpers and token-pasting register-field macros. They encode bit positions and bit masks only; register offsets are not provided by this file.

Major visible groups are:

- CR0 lane analog RX trim/control continuation: `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`, `DPCSSYS_CR0_LANEX_ANA_RX_CDR_VREG`, and `DPCSSYS_CR0_LANEX_ANA_RX_VREG_CTRL` define VDAC ranges, CDR/vreg gain and bypass controls, ATB measurement selectors, and reserved high bits.
- CR0 raw lane PCS TX/RX interface: `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_*` and `RX_*` groups define override and PCS input/output fields for reset, request/ack, rate, width, P-state, low-power detect, MPLL selection/enabling, DETRX, VBOOST, IBOOST, beacon, data enable, async data, adaptation, VCO/ref load overrides, termination controls, RX validity, loopback, and lane numbering.
- CR0 lane PCS ATE/test fields: `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_ATE_*` groups expose scan/test override fields for TX/RX, including rate/width/P-state, MPLL state, RX LOS thresholds, VCO/ref load overrides, test pattern/data enables, and TX beacon/async controls.
- CR0 FSM and calibration fields: `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*` groups define override control, memory/status monitors, fast-state timing or bypass values, calibration/adaptation flags, CR lock, TX DCC flags/status, OCLA monitor selection, TX EQ update flags, CMN calibration status, and RX IQ phase offset.
- CR0 interrupt controls: `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*` groups define event bits and clear/mask bits for RX reset/request/rate/P-state/adaptation, PH2 calibration, lane transceiver mode, lane loopback, DCC on-demand, and TX reset/request events.
- CR0 PMA and lane TX/RX control bridge fields: `DPCSSYS_CR0_RAWLANEX_DIG_PMA_XF_*`, `TX_CTL_*`, and `RX_CTL_*` groups bridge PCS/PMA status and overrides for lane/supervisor PMA handoff, TX/RX PMA inputs, RTUNE, MPHY, RX adaptation, TX FSM and clocks, RX LOS masks, data-enable override, and OCLA selectors.
- CR1 supervisor digital fields: `DPCSSYS_CR1_SUP_DIG_*` groups define ID code, refclk override, MPLLA/MPLLB divider and HDMI clock overrides, MPLL override input sets, SSC peak/stepsize values, charge-pump overrides, supervisor/prescaler/lane-level overrides, ASIC input mirrors, bandgap input, PMA version ID, and supervisor override outputs.
- CR1 supervisor analog fields: `DPCSSYS_CR1_SUP_ANA_*` groups define prescaler, RTUNE, bandgap, switch power measurement, pre-regulator/vref/probe controls, MPLLAB misc/override/ATB controls, MPLLAB VREG/outclk/lock/CTR/PMIX tuning fields, and reserved analog bit ranges.
- CR1 MPLL power/clock/SSC/RTUNE fields: `DPCSSYS_CR1_SUP_DIG_MPLLA_*` and `MPLLB_*` power-control groups define override bits for MPLL calibration/reset/analog enable/clock enables, HDMI divider clock disable, power-control FSM status, lock/stable/gearshift/pclk timers, DAC range/output, SSC spread type, clock-reset power-up timers, VPHUD, and RTUNE set/stat/config counters.

## Control Flow

This chunk has no runtime control flow. It affects execution only when compiled into consumers that use the generated constants for MMIO or indirect-register bitfield access.

The typical consuming flow is:

1. A DCN 4.1.0 display or PHY implementation includes `dcn_4_1_0_sh_mask.h` alongside the matching offset/base headers.
2. Register helper macros paste a register and field name into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols.
3. The helper computes masked writes or reads by shifting field values and applying the field mask.
4. The resulting operation programs or samples DPCSSYS CR0/CR1 PCS, PMA, MPLL, analog trim, interrupt, calibration, and RTUNE hardware state.

Because these are only field definitions, the chunk does not reveal the call order for link training, clock bring-up, reset sequencing, interrupt handling, or calibration. The visible field names still imply hardware sequencing constraints: reset/request/ack fields, override-enable/value pairs, clear/mask interrupt pairs, FSM status fields, MPLL lock/status fields, and timer fields must be used in coherent external code.

## State And Data Effects

The macros themselves are immutable compile-time data and do not read or write state. Consumers that use them can affect or observe several hardware state domains:

- Lane PCS state for CR0: TX/RX reset, request, acknowledge, rate/width/P-state, low-power detect, data enable, async data, beacon, DETRX, VBOOST/IBOOST, and loopback controls.
- Lane RX adaptation and calibration state: AFE/DFE adaptation, PH2 calibration, VCO/ref load overrides, RX equalization overrides, RX FOM/ACK status, IQ/phase offsets, and continuous adaptation/off-cancel status.
- Lane interrupt state: event bits, event clear bits, and IRQ mask fields for RX/TX state changes, calibration requests, lane mode, loopback, and DCC on-demand events.
- PMA bridge state: PCS-to-PMA and PMA-to-PCS handoff fields, supervisor PMA inputs, MPHY mode override, TX/RX control status, and PMA RTUNE control.
- CR1 supervisor and MPLL state: refclk source and mode selection, MPLLA/MPLLB dividers, HDMI/div clocks, override enables, SSC parameters, charge-pump values, bandgap/vref/prescaler analog controls, MPLL power-control FSM status, MPLL lock/cal/reset/analog enable bits, and RTUNE calibration set/stat values.

Several register groups use value/override-enable pairings, for example `*_OVRD_VAL` with `*_OVRD_EN` or clock-enable fields with `*_OVRD_EN`. Consumers must treat the enable bit as part of the state transition; writing the value without enabling the override may be inert, while enabling stale override values may force unexpected PHY behavior.

## Dependencies

- The same source file defines surrounding field groups before and after this chunk. This chunk depends on the file-level include guard and the rest of the generated header outside the requested range for a complete C header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` supplies the matching offset-level register API for DCN 4.1.0. For the DPCSSYS CR1 region, the visible offset header exposes indirect access windows such as `regDPCSSYS_CR1_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR1_DPCSSYS_CR_DATA`; this shift/mask chunk supplies the field layout behind those register definitions.
- Neighbor generated ASIC headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/` and `.../dcn/` define similar DPCSSYS fields for other IP revisions. The representative fields `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN__PSTATE_MASK` and `DPCSSYS_CR1_SUP_DIG_MPLLA_MPLL_PWR_CTL_STAT__MPLL_LOCK_MASK` also appear in DPCS 3.1.4/4.2.x headers, so consumers must include the correct ASIC-version header to avoid silently using the wrong register contract.
- Exact field macros searched from this chunk were not found in display C call sites in the local tree, outside generated headers. That suggests these symbols may be consumed indirectly by token-pasting macros, used by generated tables not matching the sampled names, reserved for lower-level PHY bring-up, or currently unused in this source subset.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can corrupt unrelated bits in the same hardware register, especially because most visible registers are 16-bit packed control/status words.
- Field naming is part of the API. Register helper macros commonly rely on exact token-pasted names; renaming a field or changing underscore placement can break builds even if the numeric value is unchanged.
- Reserved fields are explicitly represented by masks such as `RESERVED_*_MASK`. Consumers should avoid writing non-default reserved bits unless hardware documentation requires it.
- Override value and override-enable fields must be kept paired. Examples throughout CR0 PCS/PMA and CR1 MPLL supervisor groups expose both the data value and an enable/control bit; using only one side risks ineffective writes or unintended forced hardware state.
- Interrupt fields appear in event, clear, and mask variants. Mixing up event-read macros, clear-write macros, and mask macros would compile but can lose interrupts or leave events stuck.
- Many CR0 groups are `RAWLANEX` or `LANEX`, meaning the same field layout is reused for lane instances or indirect lane windows. Instance selection is not encoded in these field masks; it comes from external addressing/indexing code.
- MPLLA and MPLLB groups are intentionally symmetric. Copy/paste edits between A and B variants are high risk because the macros may still compile while steering the wrong PLL.
- The chunk starts mid-register group for `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE`; chunk-local completeness checks will see masks for fields whose shift definitions are partly outside this range.
- The chunk follows generated formatting and naming. Manual edits should be avoided unless they are synchronized with the source register database or generator output.

## Unresolved Cross-Chunk References

- Lines before 83927 contain the beginning of `DPCSSYS_CR0_LANEX_ANA_RX_VDAC_RANGE` and earlier CR0 lane analog RX groups. The chunk cannot fully validate that register group without lines 83924-83926 and preceding context.
- Lines after 86341 continue CR1 supervisor RTUNE and analog MPLL override-output groups, starting with `DPCSSYS_CR1_SUP_DIG_RTUNE_TX_CAL_CODE` at line 86342. Whole-CR1 supervisor coverage requires later chunks.
- The file sections for concrete lane instances, other CR blocks, and likely `SUPX` variants are outside this chunk. The relationship between `LANEX`/`RAWLANEX` macros and per-lane instance macros remains a cross-chunk concern.
- The offset/base definitions and any indirect-address programming sequence for DPCSSYS CR0/CR1 are outside this chunk. This report cannot prove which `ADDR`/`DATA` window or base index each field group uses.
- Runtime users that order resets, MPLL enable/lock polling, SSC programming, RTUNE calibration, and interrupt handling are outside this generated header. The required sequencing must be reconstructed from driver code or hardware documentation in other chunks/files.


### chunk_254b28a29892_0036 lines 86342-88724

# Chunk Research: chunk_254b28a29892_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 86342-88724

## Scope

This chunk is a generated register shift/mask section for the AMD DCN 4.1.0 `DPCSSYS_CR1` register namespace. It contains C preprocessor macros only: each register block is introduced by a `//REGISTER_NAME` comment and followed by `#define` entries for field `__SHIFT` values and field `_MASK` constants. There are no functions, data structures, executable statements, includes, or local helper APIs in this range.

The chunk starts at `DPCSSYS_CR1_SUP_DIG_RTUNE_TX_CAL_CODE` immediately after the preceding RTUNE configuration counter definitions, and ends at `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_ADPT_RESET`. The next block, `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_DAC_CTRL_SEL_1`, begins after this line range.

## APIs and Register Macro Surface

The public API exposed by this chunk is the macro naming contract consumed by DCN register access code:

- `DPCSSYS_CR1_<block>__<field>__SHIFT` gives the field bit offset.
- `DPCSSYS_CR1_<block>__<field>_MASK` gives the field mask, mostly 16-bit values with an `L` suffix.
- Reserved fields are explicitly represented, for example `RESERVED_15_10_MASK`, so generated field tables preserve the full register layout.

Major register families in this chunk:

- Supervisor digital/analog controls: RTUNE TX calibration code, MPLLA/MPLLB analog override outputs, RTUNE override/status, bandgap/reference regulator override, and MPLLA/MPLLB PMIX override controls.
- Lane 0 digital ASIC/TX controls: lane loopback and ACJTAG controls, TX override inputs/outputs, selected ASIC input/output mirrors, TX power state definitions, TX power-up timing, TX DCC bank/DAC access, TX clock alignment, TX LBERT, RX statistic/counter configuration, and TX analog override/status fields.
- Lane 0 analog TX controls: measurement override, power override, alternate bus, ATB measurement selects, DCC DAC, term code controls, clock overrides, TX misc controls, mux select, VREG control, and reserved/NC register fields.
- Lane 1 digital ASIC controls: lane loopback, TX override inputs/outputs, RX override inputs, RX EQ override inputs, ASIC input/output mirrors, CDR/VCO input mirrors, OCLA, and lane/master clock synchronization fields.
- Lane 1 TX controls: TX power state P0/P0S/P1/P2, power-up timings, DCC bank/DAC access, TX clock alignment, and TX LBERT.
- Lane 1 RX controls: RX power state P0/P0S/P1/P2, RX power-up timings, VCO calibration controls/status, XAUI comma mask, RX LBERT, CDR controls/status, DPLL frequency/bounds, adaptation configuration, adaptation reset, and adaptation status/readback fields through DFE/error slicer level fields.

Representative state-bearing field groups include:

- PLL and reference controls: `MPLLA_*`, `MPLLB_*`, `RTUNE_*`, `BG_*`, `REF_VREG_*`, `PMIX_*`.
- TX electrical controls: `TX_MAIN_CURSOR`, `TX_PRE_CURSOR`, `TX_POST_CURSOR`, `TX_*_PSTATE_*`, `TX_DCC_*`, `TERM_CODE_*`, `VREG_*`, `RBOOST`, `IBOOST`, `DCC_BYP_AC_CAP`, and clock/word-clock override enables.
- RX link and adaptation controls: `RX_*_PSTATE_*`, `RX_REF_LD_VAL`, `RX_VCO_LD_VAL`, `CDR_*`, `ALIGN_EN`, `ADAPT_*`, `CTLE_*`, `VGA_*`, `ATT_*`, `DFE*`, slicer control, and status `ASM1_DONE` bits.
- Test/debug controls: loopback (`LANE_TX2RX_SER_LB`, `LANE_RX2TX_PAR_LB`), LBERT, ATB measurement selects, OCLA, statistic counters, and pattern match controls.

## Control Flow

There is no runtime control flow in this chunk. Control flow is implicit in how driver code will use these macros:

- Callers combine a register address macro from another header with these shift/mask macros to read, write, or update individual bitfields.
- Override-enable fields, typically named `*_OVRD_EN` or similar, gate whether companion value fields take effect.
- Request/acknowledge fields such as `REQ`, `ACK`, `CTRL_UPD`, `RANGE_UPD`, `TX_ACK`, `DETRX_RESULT`, and `SMPL_CNT1_DONE` imply hardware handshakes, but this header only defines the bit positions.
- P-state and timing fields define data used by hardware state machines for TX/RX power sequencing; sequencing logic is outside this file.

## State and Data Model

The state model is a flat register-field map. Most registers are 16-bit logical layouts represented by non-overlapping masks. Fields range from single-bit enables to multi-bit numeric configuration values:

- Single-bit boolean controls and status flags use masks such as `0x0001L`, `0x0100L`, or `0x8000L`.
- Packed values use contiguous masks such as `0x003FL`, `0x07C0L`, `0x1FFFL`, or `0x7FFFL`.
- Some logical values are split across registers, for example `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, and `TX_VBOOST_DIS_TIME_12_0` plus `TX_VBOOST_DIS_TIME_13`.
- Lane 0 and lane 1 repeat many TX register layouts, but lane 1 includes substantially more RX-side and adaptation controls in this chunk.

Because this is generated register metadata, the macros themselves do not hold mutable state. Mutable state lives in the hardware registers accessed through these field definitions.

## Dependencies

Direct dependencies visible in this chunk are limited to the C preprocessor and the surrounding AMDGPU/DCN register access pattern. The macros depend on register address definitions and accessor helpers elsewhere in the driver, likely in paired `*_offset.h` headers and DCN code that uses `REG_GET`, `REG_SET`, `REG_UPDATE`, or generated register field tables.

Semantic dependencies not defined here:

- Hardware register addresses for every `DPCSSYS_CR1_*` block.
- Meaning of enumerated field values such as rates, widths, p-states, CDR modes, CTLE/VGA/DFE adaptation thresholds, PMIX selections, and LBERT modes.
- Higher-level lane ownership rules, especially fields that reference master/other lane clock synchronization.
- Hardware timing units for power-up, calibration, reset, settle, and sample-count fields.

## Risks and Edge Cases

- This is generated hardware ABI data. A wrong shift or mask can silently program the wrong bits and affect display PHY behavior, link training, calibration, clocking, or power sequencing.
- Many registers pair a value bit with an override-enable bit. Driver code that writes a value without asserting the matching override enable may have no effect; code that leaves override enables asserted can force hardware away from normal sequencer control.
- Reserved and NC fields are exposed as masks. Callers should avoid writing non-reset values into reserved fields unless the hardware specification requires it.
- Repeated lane layouts invite copy/paste mistakes between `LANE0` and `LANE1` names. The chunk includes both lane 0 and lane 1 blocks, but not always the same RX/TX coverage for each lane in this range.
- Multi-register fields require correct recomposition. For example, split timing fields and high/low pattern fields can be corrupted if only one half is updated.
- Status fields such as adaptation `ASM1_DONE`, statistic `SMPL_CNT1_DONE`, CDR/VCO status, and DCC DAC `ACK` likely require polling or clear semantics outside this header; misuse can lead to timeouts or stale reads.
- Some names appear typo-preserved from generated sources, such as `SHIFT_MASTER_LANE_ORVD_EN`; consumers must use the exact macro spelling.

## Unresolved Cross-Chunk References

- The preceding chunk defines earlier supervisor RTUNE registers such as `DPCSSYS_CR1_SUP_DIG_RTUNE_CONFIG_CNT0` and `CNT1`, which are adjacent to this chunk's `RTUNE_TX_CAL_CODE`.
- The following chunk continues lane 1 RX adaptation with DAC control select registers beginning at `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_DAC_CTRL_SEL_1`.
- Register address definitions, reset values, and any register list structures are outside this chunk.
- Lane 0 RX power/adaptation definitions may be in earlier or later chunks; this chunk only shows lane 0 RX statistic controls and lane 1 RX power/adaptation controls.
- Runtime usage sites in the AMD display driver are not visible here, so exact call paths and sequencing constraints must be resolved from driver source files that program `DPCSSYS_CR1` PHY registers.


### chunk_3466b396c1d2_0037 lines 88725-91120

# Chunk Research: chunk_3466b396c1d2_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 88725-91120

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header for AMD display hardware registers. It defines C preprocessor constants for bit-field positions and masks. The range is data-only: there are no functions, structs, enums, includes, conditionals, or executable statements.

The slice starts in the middle of the `DPCSSYS_CR1_LANE1` register family at `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_DAC_CTRL_SEL_1` and ends in the middle of the `DPCSSYS_CR1_LANE2` statistics counter family at `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_5`. Within the requested lines there are 2,178 `#define` entries: 1,089 `__SHIFT` macros and 1,089 matching `_MASK` macros.

## APIs And Data Defined

The public surface is a set of macro constants named:

- `<REGISTER>__<FIELD>__SHIFT` for the field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask value.

All values are compile-time integer literals. The visible masks are mostly 16-bit register masks with an `L` suffix, such as `0xFFFFL`, `0x7FFFL`, or bit-range masks like `0x03E0L`. Shift values are hexadecimal bit positions such as `0x0`, `0x5`, `0xa`, and `0xf`.

Major visible register groups are:

- `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_*`: tail of lane 1 receiver adaptation controls, including DFE DAC select fields, CR bank address/data, and related status controls.
- `DPCSSYS_CR1_LANE1_DIG_RX_STAT_*`: lane 1 receiver statistic load values, match patterns, statistic control registers, sample counters, counter outputs, calibration comparator clock control, and stop control.
- `DPCSSYS_CR1_LANE1_DIG_MPHY_RX_*`: lane 1 MPHY receive PWM, termination, and PWM clock stable count controls.
- `DPCSSYS_CR1_LANE1_DIG_ANA_*`: digital-to-analog override/status definitions for TX, RX, VCO, DAC, AFE, slicer, IQ phase, calibration DAC control, signal-change enable, phase adjust clock, SIGDET, MPHY, and DCC DAC paths.
- `DPCSSYS_CR1_LANE1_ANA_TX_*` and `DPCSSYS_CR1_LANE1_ANA_RX_*`: analog lane 1 TX/RX control, override, measurement, ATB, calibration, clock, power, CDR, slicer, squelch, VDAC, and regulator fields.
- `DPCSSYS_CR1_LANE2_DIG_ASIC_*`: start of lane 2 ASIC-facing override/input/output fields for lane, TX, RX, EQ, CDR/VCO, OCLA, and additional override registers.
- `DPCSSYS_CR1_LANE2_DIG_TX_PWRCTL_*`: lane 2 TX power-state, power-up timing, and DCC DAC control fields.
- `DPCSSYS_CR1_LANE2_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`, and `RX_STAT_*`: lane 2 RX power-state, VCO calibration, CDR, DPLL bounds, adaptation configuration/status, DFE/slicer offsets, and receiver statistics fields.

Representative field categories include enable bits, override bits, power state controls, calibration request/acknowledge/status flags, adaptation engine controls, DFE tap codes, CTLE/VGA/ATT values, VCO calibration counters, CDR frequency/code fields, TX/RX termination codes, DAC ranges/selectors, data masks, match patterns, sample counters, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. The definitions are consumed by other C code through preprocessor expansion.

The normal consuming flow is:

1. A DCN 4.1.0 driver source includes this `*_sh_mask.h` header with the matching offset header.
2. Register helper macros paste symbolic register and field names into `__SHIFT` and `_MASK` identifiers.
3. Call sites use the mask and shift constants to prepare MMIO register writes or decode register reads.

This chunk therefore contributes bit layout metadata, not behavior. Any sequencing requirements such as power-state transitions, calibration waits, reset toggling, or status polling live in driver code outside this header.

## State And Side Effects

The macros describe hardware register state but do not mutate it. Visible state domains include:

- Lane 1 RX adaptation/statistics and analog TX/RX state.
- Lane 2 ASIC override state, TX/RX power control state, VCO calibration state, CDR/DPLL state, adaptation state, and RX statistic state.
- Status and completion fields such as `*_DONE`, `*_ACK`, `*_STATUS`, `*_STAT`, and `*_READY`-style fields where present.
- Reserved bit fields that must generally be preserved by read-modify-write consumers.

Side effects happen only when downstream code writes registers using these masks. Important side-effect-prone fields in this range include reset fields, override enable fields, power-state fields, calibration controls, DCC DAC selectors, and statistic counter start/stop/pause/clear fields.

## Dependencies

This header chunk depends on the generated naming contract shared across AMD DC register headers:

- Matching register offset macros should exist in the corresponding DCN 4.1.0 offset header.
- Consumers expect every field to have both a `__SHIFT` and `_MASK` macro. This chunk satisfies that pairing for all 1,089 visible fields.
- Register access helpers elsewhere depend on exact token spelling. For example, a helper referencing `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CTL1__STAT_CLK_EN_MASK` requires this exact macro name.
- Hardware documentation or generation scripts define the underlying bit layout; the header itself has no validation logic.

The lane 2 definitions mirror many lane 1 patterns, but this chunk is not a complete lane-to-lane comparison because it starts after earlier lane 1 definitions and ends before lane 2 is complete.

## Risks

- Incorrect mask/shift values would directly corrupt MMIO bitfield access. The file is generated-style and should not be hand-edited without regenerating or validating against the hardware source.
- Reserved fields are explicitly defined. Consumers that write whole registers without preserving reserved masks can alter undocumented hardware state.
- Several registers contain control bits for calibration, resets, power states, overrides, and statistic counter operation. A mistaken field selection can produce hardware bring-up, link-training, or signal-integrity failures.
- The chunk boundaries split logical register families. A reviewer using only this report should not assume lane 1 or lane 2 coverage is complete.
- Macro names are long and mechanically similar. Copy/paste errors between `LANE1` and `LANE2`, `TX` and `RX`, or `EVEN` and `ODD` fields are a realistic integration risk in consumers.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier part of `DPCSSYS_CR1_LANE1`, including the beginning of its RX adaptation controls before `DAC_CTRL_SEL_1`.
- The following chunk contains the continuation after `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_5`, likely including the remaining lane 2 statistic counters and later lane 2 or subsequent lane register families.
- Matching address/offset definitions for these symbolic registers are outside this chunk and must be checked in the corresponding `dcn_4_1_0_offset.h` region.
- Runtime users of these macros are outside this header. Any actual control-flow semantics for resets, calibration, power-up timing, DPLL/CDR programming, and statistic collection must be resolved in AMD DC driver source files that include this generated mask header.


### chunk_eb327814c072_0038 lines 91121-93520

# Chunk Research: chunk_eb327814c072_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 91121-93520

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR1 PHY/register fields. It contains only C preprocessor constants: paired `__SHIFT` and `_MASK` macros grouped under register-name comments. There are no functions, structs, enums, executable statements, or include-guard transitions in this range.

The range starts at `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_6`, after the preceding lane 2 RX statistic counters, and ends inside `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` after its first three shift macros. It contains 221 register comment groups and 2,179 `#define` directives.

Visible register families cover the tail of CR1 lane 2 RX statistics and analog TX/RX controls, the beginning and most of CR1 lane 3 ASIC/TX power/RX statistics/analog TX controls, CR1 RAW common PLL/AON/power-management registers, and the first CR1 RAWLANE0 PCS transmit override/input fields.

## APIs And Data Defined

- The public API surface is the generated macro namespace `DPCSSYS_CR1_*__<FIELD>__SHIFT` and `DPCSSYS_CR1_*__<FIELD>_MASK`.
- Each register group exposes bit positions and masks for a 16-bit-looking DPCSSYS/DPCS indexed register. Most masks use `0x....L`, with full-width fields using `0xFFFFL`.
- These macros are consumed through token-pasting register helpers together with generated offset constants, typically `ixDPCSSYS_*` definitions from DPCS offset headers.
- Reserved fields are explicitly named, for example `RESERVED_15_6`, `RESERVED_15_15`, or plain `RESERVED`. They are part of the generated bit layout and should not be treated as usable feature controls.

Major visible groups:

- Lane 2 RX statistic tail: `STAT_CNT_6`, calibration comparator clock controls, pattern match controls `MATCH_CTL2` through `MATCH_CTL5`, sample-count delay/disable control, and statistic stop control.
- Lane 2 digital MPHY/RX/analog overrides: PWM polarity and stable-count fields, RX low-speed termination count, TX analog override enable/data-rate/clock/reset controls, TX termination-code overrides, TX equalization/pre/post/leg-pull controls, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/signal-change controls, analog status, RX termination, MPHY, signal-detect, and TX DCC/DAC override fields.
- Lane 2 analog register views: TX measurement, power, alternate bus, ATB, DCC DAC/control, termination, override clock, misc, mux, VREG, reserved registers, and RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB/VDAC/VREG controls.
- Lane 3 digital ASIC and TX/RX controls: lane override inputs, TX override input groups 0-5, TX override outputs, ASIC in/out observation fields, TX power-state fields for P0/P0S/P1/P2, TX power-up timers, DCC CR bank and DAC controls, TX clock alignment, LBERT, RX statistic load/mask/match/control/sample/counter fields, and analog TX override/equalization/status/DCC fields.
- Lane 3 analog TX register views: measurement, power, alternate bus, ATB, DCC, termination, override clock, misc, mux, VREG, and reserved fields.
- CR1 RAW common controls: common control bits, MPLLA/MPLLB override, bandwidth, and spread-spectrum controls, lane FSM extension, MPLL state control, TX calibration code, SRAM init state, OCLA, supervisor analog override, PCS/FW ID codes, AON RTUNE values for RX/TXDN/TXUP indices 0-7, SRAM bitline config, power-gating override in/out, supervisor override in, VREF status, reset/request handshake override and ASIC in/out observation, reference-range override, and miscellaneous AON configuration.
- CR1 RAWLANE0 PCS transmit start: `XF_TX_OVRD_IN`, `XF_TX_OVRD_IN_1`, and the first visible shift macros for `XF_TX_PCS_IN`.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants used by later C code to form field updates against hardware registers.

The usual consuming flow is:

1. A DCN 4.1.0 implementation includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h`.
2. Register macros or tables select an address/index macro such as `ixDPCSSYS_CR1_RAWCMN_DIG_MPLLA_OVRD_IN` from a DPCS offset header.
3. Field update helpers combine the register address with `__SHIFT` and `_MASK` macros from this header to pack, mask, read, or update specific bitfields.
4. The resulting MMIO or indexed-register operation programs link PHY, lane power, PLL, calibration, status, or diagnostic state.

Incorrect values here alter behavior indirectly. A wrong shift can place a value in the wrong field; a wrong mask can preserve, clear, or overwrite unrelated bits; and a wrong register/field prefix can make token-pasting consumers fail to compile or silently address the wrong field.

## State And Data Effects

- This chunk does not mutate software state by itself.
- Its constants describe mutable hardware state for DPCSSYS CR1 lane and common PHY blocks.
- Lane 2 and lane 3 fields affect or observe TX/RX analog enablement, reset, data-rate selection, power state, RX statistics, pattern matching, calibration, equalization, termination, DCC/DAC controls, signal detect, CDR/VCO, squelch, VREG, and diagnostic/ATB paths.
- RAW common fields affect or observe MPLLA/MPLLB force/bandwidth/SSC controls, reference-clock controls, SRAM initialization/bitline settings, power-gating and isolation overrides, VREF calibration done state, reset/request handshakes, reference-range override, and resistor tuning values.
- Many `*_OVRD_EN` fields gate corresponding `*_OVRD_VAL` fields. The macros do not enforce those relationships; consuming code must program value and enable bits coherently.
- Counter and status fields such as `STAT_CNT_*`, `SMPL_CNT1_DONE`, `*_ASIC_IN/OUT`, `VREF_CAL_DONE`, and ID-code fields are likely read/observe paths, while override and control fields are likely write/update paths. The header itself does not encode access permissions.

## Dependencies

- Direct DCN 4.1.0 include sites found in this tree are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and DCN 4.0.1 GPIO factory/translate files.
- This shift/mask header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` for ordinary DCN register offsets.
- The DPCSSYS CR1 register names visible here correspond to indexed DPCS offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, for example `ixDPCSSYS_CR1_LANE3_DIG_ASIC_LANE_OVRD_IN`, `ixDPCSSYS_CR1_RAWCMN_DIG_MPLLA_OVRD_IN`, and `ixDPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`.
- Runtime use depends on AMD display register helper infrastructure such as generated register-list macros, token-pasting `REG_FIELD`/field-update patterns, and the DC/DMUB/IRQ/clock/GPIO code that chooses which registers to access.
- Semantic validation depends on the hardware register database or generator that produced this header; the chunk alone provides names, shifts, and masks, not reset values, access type, programming sequences, or timing requirements.

## Risks And Invariants

- Numeric fidelity is the core invariant. These generated constants are hardware ABI data, so even a one-bit shift or mask change can silently corrupt PHY programming.
- Every field normally appears as a `__SHIFT` macro and a matching `_MASK` macro. The final register group is intentionally incomplete in this chunk because later `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` shift and mask macros continue after line 93520.
- Register-family prefixes encode topology. Confusing `LANE2`, `LANE3`, `RAWCMN`, or `RAWLANE0`, or confusing CR1 with another CR instance, can compile if similarly named macros exist but address the wrong lane or common block.
- Reserved masks should be preserved by read-modify-write users unless hardware documentation explicitly says otherwise. Some reserved fields occupy high bits or gaps between live controls.
- Override controls are risk-sensitive. Fields named `*_OVRD_EN`, reset override, power override, PLL force override, isolation override, RX/TX power controls, and DCC/DAC settings can affect link bring-up, power sequencing, calibration, and signal integrity.
- Status/counter fields and control fields share the same macro style. Consumers must know from external register semantics whether a field is read-only, write-one, self-clearing, sticky, or ordinary read/write.
- The file is generated and extremely large. Manual edits are brittle and may be overwritten or diverge from offset headers and silicon documentation.

## Unresolved Cross-Chunk References

- Lines before 91121 contain earlier `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_*` groups and the beginning of lane 2 RX statistic programming context.
- Lines after 93520 contain the remainder of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`, including additional shift macros and all corresponding masks, plus later RAWLANE0/other PHY fields.
- Offset/address definitions are outside this chunk. For the DPCSSYS names here, indexed offsets appear in DPCS offset headers rather than in this shift/mask slice.
- Runtime programming sequences for MPLL, TX/RX lane power, DCC/DAC calibration, RX statistics, signal detect, VREF, RTUNE, and power-gating overrides are implemented outside this header.
- The generator source and hardware database that define access permissions, reset values, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.


### chunk_e0b1aae250f9_0039 lines 93521-95940

# Chunk Research: chunk_e0b1aae250f9_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 93521-95940

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header. It defines bit-field preprocessor constants for DPCSSYS CR1 raw lane digital PCS/PMA/FSM/IRQ/TX/RX control registers. There are no functions, structs, enums, storage objects, or executable C statements in this range.

The range contains 2,147 `#define` lines grouped by 273 register comments. Of those defines, 1,072 are `__SHIFT` constants and 1,075 are `_MASK` constants. All visible symbols are for `DPCSSYS_CR1_RAWLANE*`: 909 defines for raw lane 0, 962 for raw lane 1, and 276 for the beginning of raw lane 2.

The chunk starts in the middle of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`, covers the remainder of raw lane 0, covers a complete repeated raw lane 1 block, and ends after `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_EQ_DELTA_IQ_OVRD_IN`.

## APIs And Data Defined

This header exports C preprocessor constants used by AMD display code to manipulate hardware register fields:

- `DPCSSYS_CR1_RAWLANE<n>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 16-bit register.
- `DPCSSYS_CR1_RAWLANE<n>_<REGISTER>__<FIELD>_MASK`: mask for the same field.

Major visible register families:

- PCS transmit-side control and handshake fields: `TX_PCS_IN`, `TX_OVRD_OUT`, `TX_PCS_OUT`, plus lane 1 and lane 2 `TX_OVRD_IN`, `TX_OVRD_IN_1`, and `TX_OVRD_IN_2`. These cover reset, request, power state, low-power detect, width/rate, MPLL selection/enables, master MPLL state, detect-RX request/result, VBOOST/IBOOST, beacon, TX main/pre/post cursor values, transmit data enable, loopback, data swap, and clock-sync override fields.
- PCS receive-side override/control/status fields: `RX_OVRD_IN`, `RX_OVRD_IN_1` through `_3`, `RX_PCS_IN` through `_4`, `RX_OVRD_OUT`, `RX_PCS_OUT`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_TXPRE_DIR`, `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `RX_EQ_DELTA_IQ_OVRD_IN`, `RX_EQ_OVRD_IN_1`, `RX_EQ_OVRD_IN_2`, and `RX_PH2_CAL`. These cover RX rate/width/power state, reset/request overrides, LOS threshold, AFE/DFE adaptation controls, continuous adaptation/off-cancel controls, CDR VCO/ref load values, equalizer tap/gain/boost/pole settings, adaptation acknowledge/FOM readback, TX-pre/main/post direction feedback, phase-2 calibration, and RX data enable controls.
- Lane metadata and reserved registers: `LANE_NUMBER`, `RESERVED_1`, and `RESERVED_2` define lane identification and full-width reserved register masks.
- ATE override registers: `ATE_OVRD_IN`, `PCS_XF_ATE_RX_OVRD_IN`, `PCS_XF_ATE_TX_OVRD_IN`, `PCS_XF_ATE_TX_OVRD_IN_1`, and additional ATE RX override registers define production/test override fields for RX/TX resets, requests, adaptation enables, data enables, TX cursor values, IBOOST/VBOOST, MPLL selection/enables, equalization controls, CDR load values, power state, rate/width, and related enable bits.
- FSM and calibration/status registers: `DIG_FSM_FSM_OVRD_CTL`, `MEM_ADDR_MON`, `STATUS_MON`, `FAST_RX_*`, `FAST_SUP`, `FAST_TX_*`, `CMNCAL_MPLL_STATUS`, `FAST_FLAGS`, `CR_LOCK`, `TX_DCC_FLAGS`, `TX_DCC_STATUS`, `FSM_OCLA`, `TX_EQ_UPDATE_FLAG`, `CMNCAL_RCAL_STATUS`, and `RX_IQ_PHASE_OFFSET`. These expose finite-state-machine override controls, memory/status monitoring, fast calibration state encodings, MPLL/RCAL state, data-clock-correction state, clock-recovery lock, and observable debug/status fields.
- IRQ control fields: `RESET_RTN_REQ`, RX reset/request/rate/pstate/adapt/phase-2-cal/loopback IRQ and clear registers, TX reset/request IRQ and clear registers, `DCC_ONDMD_IRQ`, and `IRQ_MASK` / `IRQ_MASK_2`. These provide per-lane interrupt status, clear, and mask bit layouts.
- PMA transfer/interface fields: `DIG_PMA_XF_LANE_OVRD_IN`, `LANE_OVRD_OUT`, `SUP_OVRD_IN`, `SUP_PMA_IN`, `SUP_PMA_IN_1`, `TX_OVRD_OUT`, `TX_PMA_IN`, `RX_OVRD_OUT`, `RX_PMA_IN`, `LANE_RTUNE_CTL`, `MPHY_OVRD_IN`, `MPHY_OVRD_OUT`, and `RX_ADAPT_OVRD_OUT`. These cover lane transfer handshakes, PMA-side rate/width/power state, MPLL/PHY controls, TX/RX data enable/status, termination tune controls, MPHY override fields, and RX adaptation outputs.
- TX/RX lane-local control blocks: `DIG_TX_CTL_*` and `DIG_RX_CTL_*` expose FSM control, TX clock/DCC status, OCLA/UPCS debug, RX LOS mask control, RX data enable override control, off-cancel/continuous adaptation status, and RX FSM configuration.

Lane 1 is the most self-contained part of this range: it starts at `DPCSSYS_CR1_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN` and proceeds through `DPCSSYS_CR1_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN_2`, matching the broad lane-0 structure and leading into the lane-2 repeat. Lane 2 is only partially visible.

## Control Flow

There is no runtime control flow. This chunk has no branches, loops, function calls, inline helpers, preprocessor conditionals, or include-guard logic. The only ordering is generated register-map order:

1. Finish an already-open raw lane 0 PCS TX input register.
2. Define raw lane 0 PCS RX/TX, FSM, IRQ, PMA, TX control, RX control, ATE, and late PCS override field layouts.
3. Define the same raw lane 1 register-family sequence from TX overrides through late PCS override fields.
4. Start the raw lane 2 sequence and continue through RX equalizer delta-I/Q override fields.

Runtime sequencing, register polling, write ordering, and interrupt handling live in consumers that include this header and use these masks with register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver structures, read hardware, write hardware, take locks, or register callbacks.

The constants indirectly affect hardware state when used by AMDGPU/DC display register access code. Incorrect values here would shift or mask the wrong bits inside DPCSSYS CR1 raw lane registers, affecting link bring-up, TX/RX reset/request handshakes, rate/width/power-state programming, MPLL selection, RX CDR load programming, adaptation/calibration flows, equalization, IRQ masking/clearing, lane loopback/data enables, and ATE/diagnostic override behavior.

Most visible masks are 16-bit values with `L` suffixes. Reserved fields are explicitly represented, commonly covering the unused high bits of each 16-bit register. Multi-bit fields include rate/width/pstate, VCO/ref load values, equalizer gains/taps/boosts, FSM state encodings, IRQ masks, TX cursor values, and PMA/MPHY tuning controls.

## Dependencies

Visible and inferred dependencies:

- Matching offset/address definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk only defines field positions and masks, not register addresses.
- Consumers depend on AMD display register helper macros that combine register offsets with `__SHIFT` and `_MASK` symbols for read-modify-write operations.
- The macro namespace and register naming convention must stay synchronized with generated ASIC register metadata. The source alone does not prove silicon semantics such as read-only, write-one-to-clear, timing requirements, or reset values.
- Driver code that manages DisplayPort/USB-C PHY lanes, link training, RX adaptation, DPCS/PMA handshakes, IRQ service, diagnostics, and ATE paths may include or indirectly consume these definitions.
- Cross-lane code likely assumes the raw lane blocks are structurally repeated; lane-indexed tables or macro expansion can rely on the `RAWLANE0`, `RAWLANE1`, `RAWLANE2` naming and matching field layouts.

## Risks And Invariants

- Boundary risk: line 93521 starts inside `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`; the `RESET`, `REQ`, and `PSTATE` shift definitions at lines 93518-93520 are outside this chunk, while their masks are inside this chunk.
- Boundary risk: line 95940 ends at the final mask for `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_EQ_DELTA_IQ_OVRD_IN`; the next raw lane 2 registers, beginning with TX/RX termination control override/input and RX EQ override blocks, are outside this chunk.
- Every field should have a consistent shift/mask pair. The overall count mismatch in this chunk, 1,072 shifts versus 1,075 masks, is explained by the mid-register start; consumers need the adjacent chunk to see all pairs in context.
- Register definitions are highly repetitive across raw lanes. A generation or copy error can be hard to notice because lane names and field names differ only by numeric lane index and suffix.
- Reserved masks are part of the generated ABI surface. Consumers should avoid writing reserved bits unless hardware documentation explicitly allows it.
- IRQ clear and mask fields are adjacent to similarly named status fields. Misusing a `_CLR`, `_IRQ`, or `_IRQ_MASK` macro could leave interrupts stuck, clear the wrong status, or suppress lane events.
- ATE and override-enable fields can bypass normal hardware/FSM control. Incorrect masks for enable bits can force resets, requests, data enables, MPLL state, or adaptation controls unexpectedly.
- RX calibration/equalization fields include analog tuning values such as CDR load, EQ gains/taps, boost, pole, phase-2 calibration, and delta-I/Q. Wrong bit positions could cause link instability rather than an obvious software fault.
- PMA and PCS fields describe handshakes between digital PCS/FSM logic and physical analog PMA/MPHY logic. A correct register offset with an incorrect field mask is still enough to break lane startup or power transitions.

## Unresolved Cross-Chunk References

- The complete start of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` is in the previous chunk, including its comment and the first three shift definitions.
- Earlier raw lane 0 TX override input registers are before this range; this chunk only includes their later continuation through lane-0 PCS/FSM/IRQ/PMA/TX/RX/ATE blocks.
- The rest of raw lane 2 after `RX_EQ_DELTA_IQ_OVRD_IN` is in the next chunk, including termination control, RX EQ override, RX phase-2 calibration, FSM, IRQ, PMA, TX/RX control, and ATE blocks.
- Raw lanes beyond lane 2 are not visible in this range; whether lane 3 and later repeat this exact structure must be confirmed in following chunks.
- Field access semantics such as read-only status, write-one-to-clear behavior, side effects, reset defaults, and required polling delays are not represented in this header slice and must be resolved from consumer code or hardware register documentation.
- The matching offset header and any generated register lists are outside this chunk, so this report cannot verify that these field layouts are paired with the correct register addresses.


### chunk_b3b04d3210e0_0040 lines 95941-98384

# Chunk Research: chunk_b3b04d3210e0_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 95941-98384

## Scope

This chunk is a data-only slice of the generated DCN 4.1.0 shift/mask header. It contains C preprocessor constants for DPCSSYS CR1 raw lane and always-on raw lane digital PHY register fields. There are no functions, structs, enums, include guards, executable statements, or runtime branches in this line range.

The chunk begins cleanly at `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_TXRX_TERM_CTRL_OVRD_IN`, after earlier RAWLANE2 PCS register definitions that are outside this range. It then covers the remainder of visible RAWLANE2 PCS/FSM/IRQ/PMA/TX_CTL/RX_CTL/ATE definitions, a full visible RAWLANE3 register sequence from PCS TX override through PCS/FSM/IRQ/PMA/TX_CTL/RX_CTL/ATE definitions, the RAWAONLANE0 always-on lane sequence, and the first six RAWAONLANE1 always-on lane registers. The range ends cleanly after `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_EVEN_VDAC_OFST`; subsequent RAWAONLANE1 fields continue after the chunk.

## APIs And Data Defined

- The public surface is a generated macro API with names of the form `DPCSSYS_CR1_<LANE>_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR1_<LANE>_<REGISTER>__<FIELD>_MASK`.
- This range contains 2,130 `#define` directives grouped by 314 register comment headers. The definitions are balanced: 1,065 `__SHIFT` constants and 1,065 `_MASK` constants.
- Shift constants encode the field least-significant-bit position. Mask constants encode the field bit mask as `L`-suffixed hexadecimal literals, usually for 16-bit PHY register layouts.
- RAWLANE2 coverage in this chunk includes TX/RX termination control, RX equalization override, phase-2 calibration, FSM override/status/fast flags, IRQ latches and clears, PMA transfer controls, TX/RX control status, and ATE override fields.
- RAWLANE3 coverage repeats the same general RAWLANE pattern, but starts earlier: PCS TX/RX override and input/output fields, lane number and reserved registers, ATE override fields, RX equalization overrides, FSM fast/calibration/status fields, IRQ mask/latch/clear fields, PMA transfer controls, and TX/RX control status fields.
- RAWAONLANE0 coverage contains always-on lane calibration and status fields: AFE/CTLE/DFE offsets, RX adaptation figure-of-merit and tap values, phase-adjust data, MPLL coarse tune/status/disable controls, fast flags, adaptation controls, TX/RX override input, LOS and signal-detect controls, RX override outputs, calibration codes, DCC code banks, firmware configuration words, lane transceiver mode fields, and TX/RX DCC bypass controls.
- RAWAONLANE1 coverage at the end mirrors the start of RAWAONLANE0: AFE/CTLE offset, RX adaptation IQ/FOM, DFE summer odd offset, and DFE phase even offset.
- Common field patterns include `*_OVRD_VAL` plus `*_OVRD_EN`, one-bit interrupt/status flags plus corresponding `*_CLR` registers, full-width `DATA` or `ADDR` fields, and explicit `RESERVED_*` masks.

## Control Flow

There is no local control flow. The chunk supplies constants that are consumed by driver register-access helpers and generated register tables.

Typical consuming flow is indirect:

1. A DCN 4.1 source file includes the matching generated offset header and this shift/mask header.
2. A register macro or register table selects an address macro from an offset header and one or more field macros from this header.
3. Helper macros combine a field value with `__SHIFT` and `_MASK` constants to compose a masked MMIO update or extract a field from a register read.
4. The resulting read or write affects DPCSSYS CR1 PHY lane state during link bring-up, lane training, calibration, interrupt handling, diagnostics, or power/state transitions.

The `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MASK` definitions imply producer/consumer interrupt flow, but the actual sequencing and acknowledgement logic is outside this generated header.

## State And Data Effects

- This chunk declares immutable preprocessor constants only; it allocates no storage and mutates no C state.
- At runtime, consumers use these constants to access hardware state in DPCSSYS CR1 raw lane registers.
- RAWLANE2 and RAWLANE3 fields describe per-lane PCS/PMA/FSM/IRQ state, including TX/RX data enables, reset/request handshakes, RX adaptation requests, pstate and rate interrupts, loopback enables, termination controls, equalization overrides, VCO/reference load overrides, and calibration status.
- RAWAONLANE0 and RAWAONLANE1 fields describe always-on lane analog/calibration state, including AFE/CTLE/DFE offsets, slicer controls, RX signal detect calibration and filters, MPLL calibration status, firmware configuration words, DCC calibration codes, and lane transceiver mode.
- Reserved masks are part of the data contract. Consumers should avoid writing arbitrary values into reserved ranges unless following a generated sequence or documented hardware workaround.
- Override fields are stateful at hardware level. Correct use generally requires programming the override value and override-enable field coherently, then later restoring or clearing the override if normal PHY/FSM control should resume.

## Dependencies

- Direct DCN 4.1 code includes this exact header in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, together with `dcn/dcn_4_1_0_offset.h`, and uses generated `FD_MASK`/`FD_SHIFT` style macros to populate register field tables.
- The register addresses for these `DPCSSYS_CR1_*` field names are not in this chunk. Matching `ixDPCSSYS_CR1_*` offsets are visible in generated DPCS offset headers such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`, `dpcs_4_2_2_offset.h`, and `dpcs_4_2_3_offset.h`.
- Consumers depend on exact macro spelling for token pasting. The lane instance portion, such as `RAWLANE2`, `RAWLANE3`, `RAWAONLANE0`, and `RAWAONLANE1`, is part of the ABI between generated headers and driver macros.
- Register access helper macros outside this chunk are responsible for applying the masks and shifts correctly. This header does not validate field width, legal values, reset defaults, or sequencing rules.
- The authoritative source is the generated AMD register database. Field semantics here are mostly inferable from names; detailed legal values and side effects require hardware documentation or generator metadata.

## Risks And Invariants

- Numeric fidelity is the key invariant. Any wrong bit position or mask can silently direct a valid MMIO write to the wrong PHY bit while still compiling.
- Every field in this chunk has both a shift and a mask definition. This range has clean macro boundaries at both ends, but it is not a complete source-file semantic unit because adjacent RAWLANE2 and RAWAONLANE1 register families are outside the range.
- Mask width must remain consistent with the field shift and expected field width. Examples include one-bit flags, multi-bit controls such as termination/equalization/tap values, and full-width `0xFFFFL` `DATA`/`ADDR` fields.
- Interrupt clear registers and mask registers are naming-compatible but semantically different from status registers. Accidentally using a `*_CLR` field in a read path, or a status field in a clear path, would compile but can produce incorrect interrupt behavior.
- RAWLANE2 and RAWLANE3 definitions are highly repetitive. Copy/paste or generator drift between lane instances is hard to detect by compilation alone and should be checked against offset and mask consistency.
- RAWAONLANE fields control low-level analog calibration and always-on PHY behavior. Incorrect override, calibration-code, MPLL, or DCC programming may affect link stability rather than producing an obvious software failure.
- Reserved masks occupy large portions of many 16-bit registers. Whole-register writes must preserve or intentionally set reserved bits according to the hardware contract.
- This is generated register metadata. Manual edits are high risk unless tied to a known register-map erratum and mirrored consistently across matching offset/mask files.

## Unresolved Cross-Chunk References

- Lines before 95941 contain earlier RAWLANE2 PCS definitions, including the immediately preceding `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_EQ_DELTA_IQ_OVRD_IN` group.
- Lines after 98384 continue RAWAONLANE1 with `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_ODD_VDAC_OFST`, further DFE/reference/phase-adjust/adaptation fields, and the rest of the RAWAONLANE1 always-on lane sequence.
- Register offsets for all fields are outside this chunk and must be resolved through generated DPCS/DCN offset headers.
- Runtime users that initialize, poll, mask, clear, or override these fields are outside this header. This chunk does not show which fields are safe to write together or which status bits require polling.
- Legal values, reset defaults, timing units, calibration ordering, and side effects for fields such as `FAST_FLAGS`, `FSM_*`, `IRQ_CTL_*`, `MPLL_*`, `DCC_*`, and `RX_SIGDET_*` are not documented in this slice.


### chunk_a709841f9853_0041 lines 98385-100865

# Chunk Research: chunk_a709841f9853_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 98385-100865

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask header. It contains only C preprocessor definitions for DPCSSYS CR1 register bitfields: each register comment is followed by `__SHIFT` and `__MASK` macros for that register's fields.

The range starts in the `DPCSSYS_CR1_RAWAONLANE1_DIG_*` block at `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_ODD_VDAC_OFST` and continues through the end of the lane-1 block. It then defines complete repeated field-mask blocks for `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX`. The final section starts the `DPCSSYS_CR1_SUPX_DIG_*` supervisor/PLL block, covering ID code, reference clock, MPLLA/MPLLB override, SSC, charge pump, prescaler, supervisor override/status, level override, and the beginning of MPLLA ASIC input fields. The chunk ends mid-register after the first three shift definitions for `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2`.

There are no structs, enums, functions, inline helpers, include directives, or executable statements in this range. The visible content is 368 register-comment anchors and 2,113 `#define` directives.

## APIs And Data Defined

- The public API surface is generated macros named `DPCSSYS_CR1_<block>_<register>__<field>__SHIFT` and `DPCSSYS_CR1_<block>_<register>__<field>_MASK`.
- `__SHIFT` macros provide the low bit position for a field, while `_MASK` macros provide the bit mask used by register read/modify/write helpers.
- Most visible registers are 16-bit DPCS-like fields with masks ending in `L`, commonly splitting payload bits from `RESERVED_*` fields.
- The RAWAONLANE blocks repeat the same logical fields per lane: AFE offsets, RX adaptation results, DFE tap/reference/VDAC offsets, phase adjustment, IQ adjustment, MPLL coarse tune, power-up/adaptation-done status, fast flags, slicer controls, common calibration status, adaptation control words, TX/RX overrides, signal-detect controls, DCC calibration, firmware configuration, lane transceiver mode, and TX/RX DCC controls.
- The chunk starts after the first few `RAWAONLANE1` registers, so lane 1 is only partially visible here. `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX` are visible from `DIG_AFE_ATT_IDAC_OFST` through `DIG_TX_RX_DCC_BYP_AC_CAP_IN`.
- `RAWAONLANEX` appears to be a lane-generic or broadcast-style version of the repeated lane field layout, with the same field names and mask widths as the numbered lane blocks.
- The `SUPX` block defines field masks for shared supervisor and clocking registers: IDCODE low/high, reference clock override, MPLLA/MPLLB div and HDMI clock overrides, MPLLA/MPLLB PLL override inputs, spread-spectrum peak/step-size split registers, fractional-N quotient/remainder/denominator fields, charge pump override fields, supervisor override input/output, prescaler controls, level override, and the start of MPLLA ASIC input registers.

Notable field patterns include:

- Simple payload/reserved registers, such as many `*_VDAC_OFST`, `*_REF_LVL`, `*_COARSE_TUNE`, and calibration code registers, use `DATA`, `VAL`, or named payload fields at shift `0x0` plus upper reserved bits.
- RX adaptation exposes wider named values: `ATT_ADPT_VAL`, `VGA_ADPT_VAL`, `CTLE_BOOST_ADPT_VAL`, `CTLE_POLE_ADPT_VAL`, and `DFE_TAP*_ADPT_VAL`.
- `DIG_FAST_FLAGS` packs many one-bit acceleration/bypass flags for RX startup, adaptation, AFE/DFE calibration, reference-level/IQ calibration, TX common mode, RX detect, power-up, VCO wait, and VCO calibration.
- `DIG_FAST_FLAGS_2` extends this with additional fast-path flags such as CTLE/mixer/VGA DCC, slicer offset, rate change, lane enable, and adaptation-mode related fields.
- `DIG_TXRX_OVRD_IN`, `DIG_RX_OVRD_OUT_*`, `DIG_SIGDET_OUT_OVRD`, and related signal-detect fields provide override-enable/data pairs that likely affect or observe lane bring-up and detection behavior.
- `SUPX` MPLLA/MPLLB override registers define enable, divider, V2I, standby, VCO frequency, calibration, fractional-N, clock-sync, SSC, PMIX, word-divide, and charge-pump fields for shared PLL programming.

## Control Flow

There is no runtime control flow in this chunk. These macros affect behavior only when included by AMD display/DCN code and expanded into register operations.

The typical consuming flow is:

1. DCN 4.1.0 implementation code includes `dcn_4_1_0_offset.h` and this matching `dcn_4_1_0_sh_mask.h`.
2. Register-table macros select an offset macro for a register and these field macros for the fields within that register.
3. Register helpers combine masks and shifts to pack, extract, or update hardware bitfields.
4. The resulting MMIO or indexed-register operations program display PHY lane calibration, RX adaptation, signal detection, DCC, PLL, supervisor, and clocking state.

Because this is a generated bitfield contract, control-flow impact is indirect but high leverage: a wrong shift or mask can make otherwise correct driver code set the wrong bit, preserve the wrong reserved bits, or misread a status field.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants are compile-time data used to access hardware register state.
- Hardware state represented in the RAWAONLANE portions includes per-lane analog front-end offsets, DFE and CTLE adaptation values, RX phase/IQ settings, slicer controls, calibration-complete and common-calibration status, signal-detect filtering/calibration, lane transceiver mode, firmware-managed adaptation/calibration configuration, and DCC controls.
- Hardware state represented in the SUPX portion includes shared reference-clock selection, MPLLA/MPLLB divider and HDMI clock controls, spread-spectrum parameters, fractional-N PLL parameters, PLL charge-pump settings, supervisor override handshakes, prescaler tuning, reference clock detection, VREF and TX swing controls, and MPLLA ASIC input status/configuration.
- Reserved fields are explicitly named and masked. Consumers must normally preserve reserved bits during read/modify/write operations unless hardware documentation says otherwise.
- Some fields are status-like or handshake-like (`*_DONE`, `*_STATUS`, `*_ACK`, `*_STATE`, `*_RESULT`), while others are override or configuration fields (`*_OVRD_*`, `*_EN`, `*_REQ`, `*_CODE`, `*_DIV`, `*_SEL`). The header does not encode access direction; that comes from hardware documentation and consuming code.

## Dependencies

- DCN 4.1.0 display code includes this header with the matching offset header in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and DCN 4.0.1 GPIO helper files.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk defines field positions and masks, not register addresses.
- Closely related DPCS generated headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/` expose corresponding `ixDPCSSYS_CR1_*` register offsets and related masks for DPCS revisions.
- Runtime access depends on AMD display register helpers and token-pasting macros that expect exact generated names, including the double-underscore field separator and `__SHIFT`/`_MASK` suffixes.
- Field semantics and allowed programming sequences are external to this header and live in consuming DCN/DPCS code, hardware documentation, or the generator database.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a mask or shift can silently corrupt PHY, PLL, signal-detect, calibration, or supervisor programming while leaving C compilation intact.
- The repeated RAWAONLANE blocks must remain layout-compatible across lanes unless the ASIC register database intentionally says otherwise. Copy/paste or generation drift between lane 2, lane 3, and lane X would be difficult to catch from type checking alone.
- The chunk starts inside the lane-1 block, so lane-1 completeness cannot be validated locally. Earlier lane-1 registers belong to the previous chunk.
- The chunk ends inside `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2`; local validators must treat the missing remaining shifts and masks for that register as a cross-chunk continuation, not as a malformed register definition.
- Reserved masks are part of the hardware contract. Consumers that use masks too broadly can write reserved bits; consumers that use masks too narrowly can fail to update intended fields.
- Several registers use paired override-data and override-enable fields. A wrong shift/mask pairing can produce subtle failures where the value is written but the override is not enabled, or vice versa.
- Multi-register values are split across low/high registers, such as SSC peak and step-size fields. Consumers must assemble/disassemble these fields consistently with the visible masks.
- PLL and supervisor fields are shared resources rather than per-lane-only controls. Incorrect writes can affect multiple lanes or link clocks.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `RAWAONLANE1`, including the missing lane-1 register definitions before `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_ODD_VDAC_OFST`.
- The following chunk contains the remainder of `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2`, later SUPX registers, and eventually the rest of the generated header.
- Register addresses for all fields require the matching offset headers, especially `dcn_4_1_0_offset.h` and related DPCS offset headers.
- Access direction, reset values, legal values, and sequencing constraints are not visible in this shift/mask chunk.
- Actual runtime users and the register-table macro expansions must be checked in DCN 4.1.0 resource, DMUB, IRQ, clock manager, GPIO, link/PHY, and DPCS code to determine which of these fields are actively programmed on this platform.


### chunk_1e451807ae6a_0042 lines 100866-103253

# Chunk Research: chunk_1e451807ae6a_0042

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 100866-103253

## Scope

This chunk is a generated-style AMD DCN 4.1.0 ASIC register shift/mask header slice. It contains only C preprocessor `#define` constants for 16-bit register fields. There are no functions, structs, executable statements, or inline control paths in this range.

The range starts inside `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2` and ends inside `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0`, so both boundary registers are only partially visible here.

## APIs And Constants

The public API surface is the macro namespace exposed to driver code:

- `DPCSSYS_CR1_SUPX_*__<FIELD>__SHIFT` constants define bit offsets.
- `DPCSSYS_CR1_SUPX_*__<FIELD>_MASK` constants define field masks.
- `DPCSSYS_CR1_LANEX_*__<FIELD>__SHIFT` constants define per-lane bit offsets.
- `DPCSSYS_CR1_LANEX_*__<FIELD>_MASK` constants define per-lane field masks.

The constants in this chunk cover these broad register families:

- SUPX digital MPLL A/B input fields for enable, dividers, frequency/multiplier, SSC, PMIX, clock sync, HDMI/div clocks, PHY reset, reference clock, RTUNE handshakes, and charge pump settings.
- SUPX analog controls for prescaler, RTUNE, bandgap, VREF generation, pre-regulator, MPLLA/MPLLB override, ATB measurement, PLL/VREG/charge-pump/control registers, PMIX, power-control FSM status, DAC range, lock/stable timers, PCLK timers, calibration, SSC spread type, and analog override outputs.
- Lane-level ASIC override and state fields for TX/RX requests, power state, rate, width, data enable, loopback, clock ready, detect-RX, polarity inversion, low-power detect, reset, boost controls, transceiver mode, DC coupling, FIFO/MPHY mode, terminations, IQ phase, EQ, VCO/CDR load values, and per-lane handshake outputs.
- TX power-control fields for P0/P0S/P1/P2 state programming, TX power-up timing, DCC DAC bank/address/data/control/ack fields, TX clock alignment, and TX LBERT controls.
- RX power-control fields for P0/P0S/P1/P2 state programming, RX power-up timing, VCO calibration controls/status/timers, RX LBERT, CDR controls/status, DPLL frequency/bounds, adaptive equalization configuration/status, slicer/DFE offsets, adaptation reset, DAC control selection, CR bank access, and RX statistics/match controls.

## Control Flow

There is no runtime control flow in this chunk. Control behavior is implicit in how other driver code may compose register values:

- Callers shift raw field values by the corresponding `__SHIFT` and constrain them with `*_MASK`.
- Enable/override pairs encode hardware multiplexing decisions, for example `*_OVRD_EN`, `*_OVRD_ENABLE`, `*_OVRD_SEL`, `*_CLK_EN_OVRD_EN`, and lane TX/RX override-enable fields.
- Status fields such as `*_STAT`, `*_ACK`, `*_LOCK`, `*_VALID`, `*_DONE`, `*_ERR`, and `*_RESULT` are intended to be read and decoded by external polling or state-machine code.
- Timing fields define hardware sequencing intervals but do not implement the sequence in this header.

## State

The chunk maps hardware state into named bit fields. Important state categories include:

- MPLL state: A/B enable, standby, VCO frequency, fractional-N, SSC peak/stepsize, CP/GS values, PLL lock status, calibration, reset, analog enable, feedback clock, output clocks, DAC output, PMIX mode, and power-control FSM state.
- SUPX shared analog state: bandgap enable and override, reference-clock/VPHUD controls, pre-VREG trim/mode, RTUNE configuration/status/set values, and analog comparator/clock-detect status.
- Lane TX state: request/ack, power state, rate, width, data enable, main/pre/post cursor values, HDMI mode, polarity, low-power detect, reset, boost, DCC DAC programming, clock alignment, LBERT pattern/error injection, and P-state-specific analog/digital enables.
- Lane RX state: request/ack/valid, power state, rate, width, CDR/VCO load values, CDR tracking/SSC/align controls, termination, adaptation enables, IQ phase, EQ/CTLE/DFE/VGA adaptation parameters, DPLL frequency/bounds, VCO calibration status, LBERT error count, slicer levels, and match/stat capture controls.
- Reserved and `NC` fields are explicitly mapped in many registers and should be preserved unless the hardware specification says otherwise.

## Dependencies

This header slice depends only on the C preprocessor. It has no includes or type dependencies within the requested lines.

Practical dependencies are external:

- Register address definitions are expected elsewhere, likely the paired `dcn_4_1_0_offset.h` or adjacent ASIC register headers.
- Driver register helper macros/functions elsewhere must combine these masks and shifts with MMIO read/write operations.
- Hardware semantics come from the DCN 4.1.0 register specification; this file only provides bit positions and masks.
- Consumers must use the correct instance/lane mapping for `CR1_SUPX` and `CR1_LANEX`; this chunk does not define how `X` is expanded or selected.

## Risks

- The range is generated and repetitive; hand edits risk breaking ABI-like macro names consumed across the DRM AMD display stack.
- Several fields are paired as value plus override enable. Setting a value without its corresponding override-enable bit may have no hardware effect; setting override-enable unintentionally can bypass normal hardware/firmware sequencing.
- Reserved and `NC` masks occupy real bits. Read-modify-write code must avoid clobbering reserved bits unless the caller intentionally writes a full register value from a known-safe table.
- Multi-register fields are split across registers, for example MPLL SSC peak/stepsize pieces, RX reference load values, TX VCM/VBOOST timing pieces, DPLL frequency bounds, and RX statistic masks. Consumers must combine adjacent chunks/registers consistently.
- A/B symmetry is common but not universal. MPLLA and MPLLB groups often mirror each other, while P-state and TX/RX groups have small field differences such as P2 `ALLOW_VBOOST`; copy-paste assumptions can misprogram hardware.
- This chunk exposes low-level analog, PLL, CDR, DFE, and calibration controls. Incorrect values can affect display link bring-up, signal integrity, power transitions, or lock polling.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2` begins before line 100866. The chunk includes only its later shifts and masks, not the comment header or first shift fields for SSC/PMIX-related bits.
- `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0` continues after line 103253. This chunk includes only shift definitions through `STAT_RXCLK_SEL`; masks and any remaining fields are outside the requested range.
- Address macros for all registers in this slice are outside this file region and must be correlated with offset/header chunks.
- Any driver code that reads/writes these macros is outside this chunk; usage patterns, reset defaults, polling loops, and sequencing constraints cannot be verified from this range alone.


### chunk_a0a51d1f4fae_0043 lines 103254-105671

# Chunk Research: chunk_a0a51d1f4fae_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 103254-105671

## Scope

This chunk is a generated DCN 4.1.0 shift/mask header slice for DPCSSYS CR1 lane and CR2 supervisor register fields. It contains only C preprocessor constants and register-name comments; there are no functions, structs, enums, storage objects, includes, conditionals, or executable statements.

The range starts inside `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0`, covers the remainder of many CR1 lane digital/analog/raw-lane field groups, crosses an `addressBlock: dpcssys_cr2_rdpcstxcrind` marker, and ends inside `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2`.

Within this line range there are 2,164 `#define` lines: 1,080 `__SHIFT` definitions and 1,084 `_MASK` definitions, grouped under 252 visible comment lines. The count imbalance is expected for this chunk boundary: the first register group started before line 103254, while the final register group continues after line 105671.

## APIs And Data Defined

The exported API is the generated AMD register-field macro convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit position of a field within its register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for extracting or inserting that field.

Major register families visible in this chunk:

- `DPCSSYS_CR1_LANEX_DIG_RX_STAT_*`: RX statistic controls, sample counters, statistic counters 0-6, calibration comparator clock controls, pattern match controls, stop control, and counter valid/done bits.
- `DPCSSYS_CR1_LANEX_DIG_MPHY_RX_*`: MPHY RX PWM polarity, low-speed termination count, and PWM clock-stability count fields.
- `DPCSSYS_CR1_LANEX_DIG_ANA_*`: digital override/readback surfaces for TX analog control, TX termination code, TX EQ, RX analog control and power, RX VCO, RX calibration, RX DAC controls, AFE/CTLE/scope/slicer controls, IQ phase/sense/calibration enables, analog status, MPHY override, signal-detect override, and TX DCC DAC override.
- `DPCSSYS_CR1_LANEX_ANA_TX_*` and `DPCSSYS_CR1_LANEX_ANA_RX_*`: lane analog TX/RX controls for measurement, power override, alternate bus, ATB measurement, DCC DAC/control, termination code/control, clock overrides, miscellaneous analog knobs, VREG controls, RX clock/CDR/deserializer/slicer/power/squelch/calibration, ATB reference and measurement, VDAC range, CDR VREG, and RX VREG controls.
- `DPCSSYS_CR1_RAWLANEX_DIG_PCS_XF_*`: PCS cross-interface TX/RX override, PCS input/output, RX adaptation handshake/FOM/direction fields, lane number, reserved scratch fields, ATE override paths, RX EQ delta/IQ and termination controls, and RX phase-2 calibration fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_FSM_*`: lane FSM override controls, memory/status monitors, fast-path calibration/adaptation bypass bits, common calibration status, fast flags, CR lock bits, TX DCC flags/status, OCLA enable bits, TX EQ update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR1_RAWLANEX_DIG_IRQ_CTL_*`: individual RX/TX/adaptation/lane-mode/phase-2/loopback/DCC interrupt status, clear, and mask fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX/MPHY override fields, PMA input status, lane RTUNE control, and RX adaptation override output.
- `DPCSSYS_CR1_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM controls, clock control, DCC/offcan/adaptation continuous status, loss-of-signal mask, data-enable override, and OCLA fields.
- Late CR1 ATE and master-MPLL-loop groups: ATE RX/TX override variants, RX override readback, and extra TX override input fields.
- `DPCSSYS_CR2_SUP_DIG_*`: CR2 supervisor ID code, reference-clock overrides, MPLLA/MPLLB divided and HDMI clock overrides, MPLLA/MPLLB PLL override inputs, SSC peak/stepsize split fields, fractional-N quotient/remainder/denominator fields, charge-pump overrides, supervisor override input/output, prescaler override, level override, and the start of MPLLA ASIC input fields.

Most values are 16-bit masks with an `L` suffix. Many groups use paired value/enable conventions, such as `*_OVRD_VAL` plus `*_OVRD_EN`, or register values plus explicit override-enable bits.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish the active CR1 lane RX statistic control group.
2. Define CR1 lane digital statistic, MPHY, and digital analog-override/readback fields.
3. Define CR1 lane analog TX/RX field layouts.
4. Define CR1 raw-lane PCS, FSM, IRQ, PMA, TX control, RX control, and ATE field layouts.
5. Switch to the CR2 `dpcssys_cr2_rdpcstxcrind` address block.
6. Define CR2 supervisor reference-clock, MPLLA/MPLLB, supervisor, prescaler, level, and partial MPLLA ASIC input field layouts.

Runtime sequencing is implemented by AMDGPU display code, firmware paths, and register helper macros that include this header. Those consumers combine these field constants with companion register offsets to perform MMIO or indirect register reads and writes.

## State And Data Effects

This header chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants describe stateful hardware surfaces. If used by consumers, they affect how code programs or reads lane PHY and supervisor state, including RX statistics, analog override controls, calibration and adaptation state machines, TX/RX power and reset handshakes, interrupt status/clear/mask registers, PMA/PCS cross-interface overrides, PLL/clock-generation settings, spread-spectrum clocking, fractional-N PLL parameters, charge-pump settings, and supervisor-level reference/RTUNE/level controls.

State-sensitive patterns visible in this chunk include:

- Interrupt and clear fields, especially `*_IRQ`, `*_IRQ_CLR`, and mask groups, may have sticky or write-one-to-clear hardware semantics not represented by the macros.
- Override fields generally require coherent value and enable programming; setting only a value or only an enable bit can leave hardware under firmware/default ownership or force an unintended state.
- PLL and clock fields such as `MPLLA_*`, `MPLLB_*`, SSC peak/stepsize, fractional-N quotient/remainder/denominator, CP, prescaler, and clock-sync controls are timing-sensitive and depend on external sequencing.
- Calibration/status fields for DCC, RCAL, VCO, CDR, phase, adaptation, ATB, and statistic counters are meaningful only with the correct start, poll, stop, or clear sequence in consumer code.
- Reserved and `NC*` masks are defined as field metadata but should not be treated as safe programmable state without a hardware source.

## Dependencies

- The companion offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`, supplies register addresses or indirect selectors. This shift/mask file is not sufficient for register access by itself.
- DCN 4.0.1 display components include this header with the matching offset header, including `dmub/src/dmub_dcn401.c`, `dc/irq/dcn401/irq_service_dcn401.c`, `dc/gpio/dcn401/hw_translate_dcn401.c`, `dc/gpio/dcn401/hw_factory_dcn401.c`, `dc/resource/dcn401/dcn401_resource.c`, and `dc/clk_mgr/dcn401/dcn401_clk_mgr.c`.
- Register access helpers such as AMD display `REG_GET`, `REG_SET`, `REG_UPDATE`, generated `_SR` tables, and field-descriptor macros depend on exact token-pasted names and the `__SHIFT`/`_MASK` suffix convention.
- The values depend on AMD's generated register database for DCN 4.1.0 DPCSSYS CR1/CR2. This chunk does not independently validate the masks against silicon documentation.
- Real ownership and safe sequencing may involve firmware, DMUB, PHY training code, IRQ handlers, power management, and clock manager code outside this generated header.

## Risks And Invariants

- Macro spelling is part of the ABI between generated headers and token-pasting register helpers. Renaming a register, field, suffix, lane prefix, or CR1/CR2 component would break consumers or bind them to the wrong bitfield.
- Every complete field should have a matching `__SHIFT` and `_MASK` definition with aligned width. Chunk-local audits must account for the partial first and last groups.
- CR1 lane and raw-lane prefixes are semantically important. Reusing a CR1 `LANEX`, `RAWLANEX`, PCS, PMA, IRQ, or FSM field with the wrong offset table could program a different physical lane or interface.
- PLL, clock, reset, and power fields are high risk: one-bit mistakes can cause link-training failures, invalid clocking, stuck calibration, or unsafe analog override states.
- Interrupt status and clear fields are high risk because field layout alone does not encode access type. Consumer code must know whether fields are read-only, write-one-to-clear, self-clearing, level-sensitive, or edge-sensitive.
- Multiword values are split across registers, such as SSC peak/stepsize and fractional-N PLL parameters. Consumers must compose those values in the correct order and width.
- Repeated per-domain tables are easy to copy incorrectly. Similar names for `MPLLA` versus `MPLLB`, `OVRD_IN` versus `ASIC_IN`, TX versus RX, and PCS versus PMA need exact preservation.
- Reserved masks occupy large portions of many 16-bit registers. Writing through broad masks or treating reserved fields as normal knobs could alter undocumented hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 103254 contain the comment and earlier shift definitions for `DPCSSYS_CR1_LANEX_DIG_RX_STAT_STAT_CTL0`; this chunk starts at the `SC_TIMER_MODE` and `SKIP_EN` shifts plus all masks for that group.
- The preceding `DPCSSYS_CR1_LANEX_DIG_RX_STAT_MATCH_CTL1` group and earlier CR1 lane statistic fields are outside this chunk.
- Lines after 105671 contain the remaining masks for `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2` and continue into `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_3` and later CR2 supervisor fields.
- Sibling CR0/CR2/CR3 lane or raw-lane blocks outside this range are needed to compare whether field layouts are identical across lanes or links.
- The matching offset definitions, generated register tables, and all code that sequences PHY, PCS, PMA, PLL, IRQ, and supervisor programming are outside this chunk.
- The file-level license, include guard, earlier address blocks, later address blocks, and final header close are outside this requested line range.


### chunk_592f5db8da9d_0044 lines 105672-108056

# Chunk Research: chunk_592f5db8da9d_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 105672-108056

## Scope

This chunk is a generated bitfield shift/mask slice for DCN 4.1.0 DPCSSYS CR2 registers. It starts in the middle of the `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_*` group, at the mask definitions for `MPLLA_ASIC_IN_2` followed by `MPLLA_ASIC_IN_3`, and it ends on the complete `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN` field group. The next register group, `DPCSSYS_CR2_LANE1_DIG_ASIC_TX_ASIC_IN_0`, begins immediately after this requested range.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, branches, loops, or mutable objects. The visible API surface is 2,188 `#define` lines: 1,100 `__SHIFT` macros and 1,088 `_MASK` macros, grouped under 197 register-name comments.

## APIs And Data Defined

- Every field is exported as paired macros named `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`.
- The constants describe bit positions and bit masks for indirect/indexed DPCS PHY registers, not register addresses. Matching offset headers use `ixDPCSSYS_CR2_*` names for addresses such as `ixDPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_3` and `ixDPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN`.
- Most masks in this slice are 16-bit values with `L` suffixes, such as `0xFFFFL`, `0xFC00L`, or `0x8000L`; some sibling generated DPCS headers represent the same fields with zero-extended 32-bit masks.
- The visible support/PLL groups cover MPLLA/MPLLB spread-spectrum peak and step size fields, PLL enable/divider/fractional settings, HDMI/div clock selectors, bandgap and charge-pump controls, prescaler and resistor-tune analog controls, MPLLAB analog misc/control/override fields, clock/reset timing, and RTUNE status/configuration fields.
- The visible power-control groups cover `DPCSSYS_CR2_SUP_DIG_MPLLA_MPLL_PWR_CTL_*` and `DPCSSYS_CR2_SUP_DIG_MPLLB_MPLL_PWR_CTL_*`, including override enables, power-state status, DAC maximum range, lock timers, PCLK stable timers, calibration, analog DAC output, and SSC spread type.
- The visible lane 0 groups cover digital ASIC override inputs/outputs, lane loopback controls, TX ASIC input/output state, RX ASIC output state, TX pstate controls for P0/P0S/P1/P2, TX power-up timers, DCC DAC controls, TX clock alignment, LBERT control, RX statistic/match/counter controls, digital-to-analog override outputs, lane analog TX measurement/power/ATB/DCC/termination/misc/vreg controls, and reserved analog fields.
- The visible lane 1 groups start the same repeated lane schema: lane override input, TX override input/output groups, RX override inputs including CDR/alignment/termination/equalization fields, RX override output, and lane loopback control.

## Control Flow

There is no runtime control flow inside the chunk. These macros participate in control flow only when included by register access tables or token-pasting register helper macros elsewhere.

The typical consuming flow is:

1. A DCN/DPCS implementation includes an ASIC offset header and this matching shift/mask header.
2. Register-list macros paste a register and field name into the generated `__SHIFT` and `_MASK` constants.
3. MMIO or indirect register helpers combine offset constants with field masks and shifts to construct read-modify-write operations.
4. Hardware state changes occur in the consumers, not in this header.

Because this chunk contains only field positions, it cannot identify which consumers program each register. The same DPCSSYS CR2 field families are mirrored in other generated `dpcs_*_sh_mask.h` files and paired with `dpcs_*_offset.h` indexed register addresses.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware state fields for display PHY support logic, PLLs, analog trim/control, calibration, lane TX/RX state, lane power sequencing, debug/statistics, and override paths.
- Consumers using these fields can affect link bring-up, clock generation, spread-spectrum behavior, HDMI/divided pixel clocks, analog bandgap/reference generation, resistor tuning, PLL lock timing, transmitter pstate transitions, DCC calibration, loopback, RX adaptation/equalization, and PHY test/measurement paths.
- Fields with `*_OVRD_EN` or `*_OVRD_OUT` names indicate explicit override gates or override output controls. Incorrect use can force hardware away from normal automatic sequencing.
- Fields with `RESERVED_*` masks are generated as addressable bit ranges but should be treated as reserved hardware bits unless a consuming register spec says otherwise.

## Dependencies

- This file depends on the surrounding generated DCN 4.1.0 register-map contract: macro names must match the corresponding register offset/index definitions used by AMD display code.
- The corresponding DPCS offset information is outside this source path. Nearby generated DPCS headers show indexed address macros named `ixDPCSSYS_CR2_*`, while this chunk supplies only field shifts and masks.
- Consumers are expected to be AMD display register access macros and tables, commonly built around token-pasted register/field names and read-modify-write helpers.
- Related generated headers for other ASIC versions, such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain closely related DPCSSYS CR2 field definitions. They are useful for comparison but are not substitutes for this DCN 4.1.0 contract.
- Hardware semantics beyond field names are external to this chunk. The generator source or ASIC register database is not present in the requested range.

## Risks And Invariants

- Exact macro spelling is an API invariant. Token-pasting consumers require the register and field names to remain unchanged.
- Every generated field should keep its shift and mask synchronized. A wrong shift can make a correct-looking mask write the wrong value; a wrong mask can preserve or overwrite unrelated bits.
- Reserved-bit masks must not encourage ordinary software writes to reserved fields. They are part of the generated map, but consumers should normally avoid changing them.
- Lane 0 and lane 1 blocks are heavily repeated. Copy/paste or generator errors that mix `LANE0` and `LANE1` names can compile while targeting the wrong physical lane.
- MPLLA and MPLLB blocks are similarly repeated. A mismatch between `MPLLA` fields and `MPLLB` register names would be difficult to catch at compile time if macro names still exist.
- Override-enable fields carry high behavioral risk because they can bypass hardware-managed PHY state machines for PLL, lane, TX, RX, termination, calibration, or analog controls.
- The chunk begins mid-register group: `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2` starts before line 105672, so a chunk-local pair/completeness check will not see all of that register's shift definitions.
- The chunk ends exactly after `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN`; the following lane 1 TX ASIC input fields are outside this range, so this is not the complete lane 1 block.

## Unresolved Cross-Chunk References

- Lines before 105672 contain the beginning of `DPCSSYS_CR2_SUP_DIG_MPLLA_ASIC_IN_2` and earlier CR2 support/override definitions needed for a complete support-PLL picture.
- Lines after 108056 contain the rest of the lane 1 digital/analog register fields and later DPCSSYS CR2 groups.
- The matching offset/index macros for these DPCSSYS CR2 registers are not in this chunk. Absolute register access cannot be resolved from masks and shifts alone.
- The code paths that program these fields are outside the requested range, likely in AMD display DPCS/PHY/link initialization and register helper code.
- The authoritative generator input or register database is not visible, so field names expose likely hardware purpose but not all legal values, sequencing constraints, or reset defaults.


### chunk_df5fd15ac3f9_0045 lines 108057-110447

# Chunk Research: chunk_df5fd15ac3f9_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 108057-110447

## Scope

This chunk is a generated bitfield shift/mask slice from the DCN 4.1.0 ASIC register header. It contains only C preprocessor `#define` constants and comment register headings; there are no functions, structs, enums, inline helpers, or executable statements.

The visible range starts inside the `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN` block: its heading is on line 108056, immediately before this chunk, while all six field macros are inside this chunk. The range then covers most of the CR2 lane 1 DPCS lane register field definitions and the beginning of the CR2 lane 2 definitions. It ends inside `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, after only the `RX_VCO_LD_VAL__SHIFT` macro; the remaining shift and mask macros for that register continue after line 110447.

Within the requested lines there are 2,181 visible `#define` directives under 210 visible register headings. The headings are mostly lane 1 register blocks, with 183 lane 1 headings and 27 lane 2 headings. The content is dominated by DPCS/DPCSSYS lane control fields for ASIC digital interfaces, power control, CDR/VCO/DPLL, RX adaptation/equalization/status, analog override/status, MPHY/PWM, and TX/RX analog control.

## APIs And Data Defined

The public API surface is the generated macro naming contract:

- `DPCSSYS_CR2_LANE<n>_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR2_LANE<n>_<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field.
- Register heading comments, such as `//DPCSSYS_CR2_LANE1_DIG_ASIC_TX_ASIC_IN_0`, group the field macros but are not themselves C symbols.

The macros are field definitions, not register offsets. They must be used with the matching DCN 4.1.0 offset header, `dcn_4_1_0_offset.h`, which supplies the actual register addresses. Typical consumers combine an offset macro, a shift macro, and a mask macro through AMD display register update/read helpers.

Major visible register groups include:

- Lane 1 ASIC digital interface fields: loopback controls, TX/RX request/ack state, reset, invert, data enable, lane rate/width, `MPLLB_SEL`, detect-RX request/result, beacon, main/pre/post cursor, async TX/RX data, RX adaptation enable, RX CDR tracking, RX termination, RX equalization, and RX CDR/VCO load values.
- Lane 1 digital override fields: TX and RX override inputs/outputs for lane loopback, power state, rate, width, cursor/equalization settings, reset, ack/status overrides, lane-master coordination, clock state, DWORD clock sync, and analog output overrides.
- Lane 1 TX power-control fields: P-state configuration blocks `TX_PSTATE_P0`, `P0S`, `P1`, and `P2`; TX power-up timing; DCC CR bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment and LBERT control.
- Lane 1 RX power/calibration/control fields: RX P-state blocks, RX power-up timing, VCO calibration control/time/status, CDR control/status, DPLL frequency/bounds, RX adaptation configuration and reset, adaptation/equalization status, DAC control selects, RX statistic match/control/count registers, MPHY PWM and low-speed termination controls, and RX LBERT error/control.
- Lane 1 analog digital-side overrides and status: TX override outputs, TX termination code overrides, TX EQ overrides, RX control/power/VCO overrides, RX calibration/DAC/AFE/CTLE/scope/slicer/IQ controls, analog status registers, MPHY override, signal detect override, and TX DCC DAC override outputs.
- Lane 1 analog register fields: TX measurement/power/alternate-bus/ATB/DCC/term-code/override-clock/misc/mux/VREG/reserved controls and RX clock/CDR/slicer/power/squelch/calibration/ATB/VDAC/CDR VREG/VREG control fields.
- Lane 2 beginning: lane override, TX override input/output, RX override input/output, RX override EQ, direct lane ASIC in, TX ASIC in/out, RX ASIC in, RX EQ in, and the start of RX CDR/VCO ASIC input fields.

The field widths are encoded by paired shifts and masks. Many fields are single-bit enables or statuses; others are multibit values such as `PSTATE`, `RATE`, `WIDTH`, `TX_MAIN_CURSOR`, `TX_PRE_CURSOR`, `TX_POST_CURSOR`, DFE taps, CTLE boost, VCO/ref load values, statistic selectors/counters, and analog calibration or trim values.

## Control Flow

There is no runtime control flow in this chunk. The macros affect behavior indirectly through compile-time expansion in DCN 4.1.0 display code.

The typical consuming flow is:

1. A DCN 4.1.0 implementation file includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h` header.
2. Register table macros or field-access helpers paste symbolic register and field names into generated offset, shift, and mask identifiers.
3. Register update helpers use the offset to address MMIO and use the shift/mask constants to isolate or insert individual bitfields.
4. Hardware state changes occur in the DPCS/DPCSSYS lane only when the consuming code performs MMIO reads or writes.

The visible fields participate in lane bring-up and diagnostics flows: setting resets and data enables, requesting TX/RX transitions, selecting rates and widths, managing P-states and power-up delays, calibrating RX VCO/CDR, tuning equalization and cursor values, reading acknowledgements/status bits, and forcing override paths for debug or low-level PHY control.

## State And Data Effects

This chunk has no mutable program state and performs no reads or writes. Its constants describe hardware state layout.

State affected by consumers includes:

- TX lane state: readiness, reset, inversion, data enable, request/ack handshake, low-power disable, P-state, link rate/width, MPLL selection, RX-detect request/result, beaconing, async TX, and cursor/equalization controls.
- RX lane state: reset, inversion, data enable, request/ack/valid status, P-state, rate/width, adaptation enables, CDR tracking, spread-spectrum CDR, alignment, RX termination, equalizer taps, CTLE boost, VCO/ref load values, and adaptation status.
- Power and calibration state: TX/RX P-state control, power-up delays, DCC DAC access, VCO calibration timing/status, DPLL frequency and bounds, CDR controls, and MPHY/PWM controls.
- Debug and override state: software-forced versions of lane, TX, RX, EQ, analog, MPHY, signal-detect, DCC, clock, status, and measurement fields. Most override registers follow a value bitfield plus `*_OVRD_EN` or similarly named enable bitfield pattern.
- Statistic and test state: LBERT controls/errors, RX statistic match/control/count fields, OCLA, ATB measurement fields, and analog status fields.

Because these are bitfield constants, incorrect masks or shifts can corrupt adjacent fields while still compiling successfully. Reserved fields are also represented by masks and shifts; consumers should preserve reserved bits unless the hardware specification explicitly requires otherwise.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk cannot identify MMIO addresses without it.
- The header is included by DCN 4.1.0 implementation files such as `display/dmub/src/dmub_dcn401.c`, `display/dc/irq/dcn401/irq_service_dcn401.c`, `display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, `display/dc/resource/dcn401/dcn401_resource.c`, `display/dc/gpio/dcn401/hw_translate_dcn401.c`, and `display/dc/gpio/dcn401/hw_factory_dcn401.c`.
- Register access depends on AMD display MMIO helpers and register-field macros outside this chunk. Those helpers are responsible for applying the shift and mask constants correctly.
- Closely related DPCS headers under `include/asic_reg/dpcs/`, including `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, expose similar lane field layouts. They are useful comparison points but are not authoritative for DCN 4.1.0.
- Hardware semantics depend on the DPCS/DPCSSYS CR2 lane specification and generated register database, neither of which is visible in this chunk.

## Risks And Invariants

- Macro names are part of the API. Token-pasting register-field helpers require exact register names, field names, `__SHIFT`, and `_MASK` suffixes.
- Each writable/readable field should keep a coherent shift/mask pair. The chunk boundary breaks that invariant locally for `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, whose remaining macros are outside the requested range.
- The chunk start also depends on the previous line for the `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN` heading. A report or parser that only reads headings inside this range may miss that the first six macros are grouped under that register.
- Lane 1 and lane 2 blocks are highly repetitive. Copy/paste or generation errors can compile while targeting the wrong lane prefix or carrying the wrong field width.
- Many fields are hardware-control or calibration fields. Wrong values can affect link training, PHY reset sequencing, signal integrity, power sequencing, RX lock, equalization, diagnostics, or debug overrides.
- Reserved masks are present throughout the chunk. Automated writers should avoid modifying reserved bits unless a higher-level hardware contract explicitly permits it.
- Several override registers use paired value and enable fields. Setting an override value without the corresponding enable, or enabling an override with stale value bits, can produce confusing hardware state.
- Some names appear to contain generated spelling quirks, for example `SHIFT_MASTER_LANE_ORVD_EN`. These should be treated as fixed generated API names, not manually corrected, unless all consumers and generated sources are updated consistently.

## Unresolved Cross-Chunk References

- Lines before 108057 contain the heading for the first visible register block and the preceding `DPCSSYS_CR2_LANE1_DIG_ASIC_RX_OVRD_OUT_0` block.
- Lines after 110447 contain the rest of `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, including `RESERVED_15_13__SHIFT`, `RX_VCO_LD_VAL_MASK`, and `RESERVED_15_13_MASK`, followed by more lane 2 register field groups.
- The matching offset macros that bind these field layouts to MMIO addresses are outside this chunk in `dcn_4_1_0_offset.h`.
- The consuming register tables and helper macros that decide which fields are actually read or written are outside this chunk in DCN 4.1.0 DMUB, IRQ, clock manager, resource, GPIO, PHY/DPCS, and register-access code.
- The generated source database or hardware documentation that explains legal values for multibit fields such as rates, P-states, cursor values, DFE taps, CTLE boost, VCO load values, statistic controls, and analog trims is not visible here.


### chunk_a55c36e0d1da_0046 lines 110448-112840

# Chunk Research: chunk_a55c36e0d1da_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 110448-112840

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header segment. It contains preprocessor constants only: `#define` symbols for bit shifts and masks under DisplayPort/PHY-style `DPCSSYS_CR2` lane register blocks. There are no functions, structs, enums, inline routines, runtime branches, or local storage definitions in this range.

The chunk starts inside the tail of `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, covers a long contiguous portion of lane 2 digital/analog TX/RX control and status masks, then enters lane 3 and stops partway through `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1`.

## Exported API Surface

The API surface is the macro namespace exported by this header. Each register block is introduced by a comment such as `//DPCSSYS_CR2_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, followed by paired field definitions:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, usually a 16-bit `L` literal.

These definitions are intended to be paired with corresponding register offset macros, such as `ixDPCSSYS_CR2_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, from DCN/DPCS offset headers. Consumer code includes this header indirectly or directly from DCN 4.0.1 display components, including `dmub_dcn401.c`, `irq_service_dcn401.c`, GPIO translation/factory code, clock manager code, and resource code.

Major exported groups in this chunk:

- Lane 2 ASIC RX/TX interface controls: `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_ASIC_OUT_0`, `RX_OVRD_IN_6`, `TX_OVRD_IN_5`, `TX_OVRD_OUT_1`, and `OCLA`.
- Lane 2 digital TX power control: `TX_PSTATE_P0`, `P0S`, `P1`, `P2`, TX power-up timing registers 0-5, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 2 digital RX power/control/calibration/statistics: RX P-state registers, RX power-up timing registers, VCO calibration control/time/status, XAUI common mask, RX LBERT, CDR control/status, DPLL frequency/bounds, adaptation configuration/status/reset/DAC selection, CR bank access, statistic match/control/counter registers, MPHY PWM/termination controls.
- Lane 2 digital-to-analog override/status registers: TX override outputs, TX term-code override outputs, TX EQ override outputs, RX control/power/VCO override outputs, RX calibration/DAC/AFE/scope/slicer/IQ controls, analog status registers, MPHY/sigdet/DCC DAC override outputs.
- Lane 2 analog TX/RX registers: TX override measurement, power override, alternate bus, ATB registers, DCC DAC/control, term-code control, override clock, misc registers, mux selection, TX voltage regulator control/reserved registers, RX clock/CDR/slicer/power/squelch/calibration/ATB/VDAC/CDR VREG/RX VREG controls.
- Lane 3 initial digital ASIC/TX/RX controls: lane override input, TX override inputs 0-5, TX override outputs, RX override output 0, lane ASIC input, TX ASIC input/output, RX ASIC output.
- Lane 3 digital TX power/statistic controls up to the chunk boundary: TX P-state and power-up timing registers, DCC CR/DAC registers, clock alignment, TX LBERT, RX statistic load/data/match/control registers, ending after several masks for `RX_STAT_STAT_CTL1`.

## Control Flow

There is no executable control flow. The only ordering dependency is textual: consumers rely on the C preprocessor seeing these macros before later register-field helper macro expansion. Within each register block, field `SHIFT` macros are generally listed before the corresponding `MASK` macros.

The effective control behavior is imposed by register users elsewhere:

- Read/modify/write helpers use the masks to clear field bits and shifts to place encoded field values.
- Status polling code can use mask constants to isolate hardware state bits such as ACK, VALID, CDR status, sample count done, or statistic counter done bits.
- Override-enable fields control whether software-specified values replace hardware-generated lane/PHY values.

No code in this chunk validates field values against mask width. Callers must ensure values are pre-masked or fit the documented field width.

## State And Register Semantics Visible In The Chunk

The macros expose hardware state fields and writable control fields for DPCSSYS CR2 lanes 2 and 3. Visible state categories include:

- Link/lane override state: lane serial/parallel loopback, enable bits, TX request, P-state, rate, width, MPLLB selection, data enable, main/pre/post cursor settings, HDMI mode enable, clock-ready, RX detect request, inversion, low-power detect, DC coupling, FIFO, MPHY mode, reset, boost controls, transceiver mode, and DCC bypass controls.
- Handshake/status state: TX ACK, RX ACK, VALID, adaptation status, RX async data, squelch weakkeep output, TX detect result, VCO lock/load/status bits, CDR lock/status, LBERT error/status, DCC DAC ACK, and statistic completion flags.
- Power sequencing state: TX and RX P-state fields for analog reference generation, VCM hold, analog/digital clocks, reset, serial/data enable, RX detect, VBOOST, DCC compensation calibration, PWM controls, and power-up timing windows.
- Calibration and tuning state: RX VCO calibration control/time/status, DPLL frequency/bounds, CDR PI controls, adaptation ASM thresholds/timers, ATT/VGA/CTLE/DFE status fields, DFE DAC offsets, slicer controls, analog calibration DAC controls, TX/RX termination codes, TX DCC DAC selection, analog test bus controls, VDAC ranges, and voltage regulator control fields.
- Statistic collection state: RX statistic pattern masks/matches, source selectors, correlation mode, sample counters, statistic counters 0-6, pause/clock enable/valid loss controls, and stop controls.

Most masks in this chunk are 16-bit wide, matching CR-style register fields. Some names expose reserved or no-connect fields (`RESERVED_*`, `NC*`) that still occupy defined bit ranges and must be preserved by read/modify/write operations.

## Dependencies

Primary dependencies:

- The matching offset/address header for the same hardware IP generation. The symbols here identify fields but not register addresses.
- Common AMD display register access macros that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK` naming.
- Hardware documentation or generated register database that defines the semantics of each bitfield. This source appears generated and does not explain allowable encoded values.

Adjacent/generated dependencies:

- Neighboring portions of `dcn_4_1_0_sh_mask.h` define the preceding lane 2 fields before line 110448 and the remaining lane 3 fields after line 112840.
- Comparable DPCS headers, such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain homologous symbols and can reveal generation differences or IP-version drift.

## Risks And Notes

- The chunk is generated-style data. Hand edits are high risk because a single incorrect shift or mask can corrupt hardware register programming while still compiling cleanly.
- The line range begins mid-register and ends mid-register, so chunk-local validation cannot prove complete field coverage for those two edge blocks.
- There is at least one apparent spelling anomaly preserved in macro names: `SHIFT_MASTER_LANE_ORVD_EN` appears in lane 2 `DIG_ASIC_TX_OVRD_IN_5`, matching the generated symbol spelling but likely meaning `OVRD`. Consumers must use the exact generated name.
- Several fields are named only `RESERVED`, `RESERVED_*`, or `NC*`. Callers should avoid writing meaningful values into those fields unless hardware documentation explicitly requires it.
- Some field names are lower-level analog/PHY concepts rather than display pipeline concepts. Misusing them can affect link training, PHY bring-up, power sequencing, RX detection, signal integrity, or debug paths.
- The generated literals are mostly narrow `0x....L` masks, while related IP headers sometimes use wider `0x0000....L` forms. Any comparison or generation tooling should compare numeric values, not literal formatting.
- Because there is no type safety, duplicate-looking field concepts across lanes and P-states are easy to mix. Lane 2 and lane 3 prefixes must remain intact when building register tables or macros.

## Unresolved Cross-Chunk References

- Preceding chunk needed: `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1` starts before line 110448. This chunk contains only its masks for `RX_VCO_LD_VAL` and `RESERVED_15_13`; its comment and shift definitions are immediately above this line range.
- Following chunk needed: `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1` continues after line 112840. This chunk includes all shifts and masks through `STAT_CNT_4_EN_MASK`; masks for `STAT_CNT_5_EN`, `STAT_CNT_6_EN`, `RESERVED_8_7`, `SC_PAUSE`, `STAT_CLK_EN`, `DATA_DLY_SEL`, `VLD_LOSS_CLR`, and `VLD_CTL` are outside the requested range.
- Whole-file merge should reconcile this chunk with neighboring lane 2/lane 3 chunks to identify repeated lane patterns, omitted lane 3 RX power/VCO/adaptation/analog sections, and whether all lane variants are generated consistently.


### chunk_d0a1c7d173de_0047 lines 112841-115262

# Chunk Research: chunk_d0a1c7d173de_0047

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 112841-115262

## Scope

This chunk is part of a generated AMD DCN 4.1.0 ASIC register shift/mask header. It contains preprocessor constants only: no functions, types, executable statements, includes, or local control-flow constructs. The visible range has 2,152 `#define` entries split into 1,072 `__SHIFT` constants and 1,080 `_MASK` constants, grouped by 270 register comments.

The line range begins inside an existing register block, `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1`, with only its later mask definitions visible. It ends at the comment for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP`; the shift/mask definitions for that final commented register begin after this chunk.

## API Surface

The public API exported by this chunk is the macro namespace for DCN 4.1.0 DPCSSYS CR2 PHY/register fields. Each register group follows the generated naming convention:

- `DPCSSYS_CR2_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR2_<block>_<register>__<field>_MASK`

The constants define bit positions and masks for 16-bit register fields, usually with masks ending in `L`. Consumers are expected to combine these constants with the corresponding register address definitions from sibling generated ASIC register headers and with AMDGPU/DC register access helpers.

Major visible macro families:

- `DPCSSYS_CR2_LANE3_*`: tail of lane 3 digital RX statistics, analog TX override/status, TX DCC, termination, VREG, ATB, and miscellaneous analog TX control fields.
- `DPCSSYS_CR2_RAWCMN_*`: raw common digital controls for PHY reset, MPLLA/MPLLB overrides, SSC controls, lane FSM extension, common control, MPLL state, calibration status, OCLA, always-on common rtune values, SRAM bootloader config, power-gate overrides, supervisor overrides, VREF stats, resource handshakes, reference range override, and miscellaneous common config.
- `DPCSSYS_CR2_RAWLANE0_*`: raw lane 0 PCS/PMA/FSM/IRQ/TX/RX/ATE register fields. This is the largest complete block in the chunk.
- `DPCSSYS_CR2_RAWLANE1_*`: beginning of raw lane 1 PCS and FSM fields, structurally mirroring lane 0 up to the `FAST_RX_PWRUP` boundary.

## Register Groups And State

### Lane 3 Tail

The first lines complete `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1` masks for statistic counter enables, pause/clock controls, data delay selection, valid-loss clear, and valid control. The matching shifts for this register are in the preceding chunk.

The following lane 3 RX statistic groups define sample-count and statistic-counter readback fields:

- `SMPL_CNT1` and `STAT_CNT_0` through `STAT_CNT_6` use 15-bit count fields plus a `SMPL_CNT1_DONE` bit.
- `CAL_COMP_CLK_CTL` controls precharge and reference divider count.
- `MATCH_CTL2` through `MATCH_CTL5` define pattern and pattern-mask slices for CR1A/CR1B bits 19:5.
- `STAT_CTL2` and `STAT_STOP` expose sample/count delay and stop controls.

The lane 3 analog TX groups define override and observation state for transmitter hardware:

- `DIG_ANA_TX_OVRD_OUT`, `DIG_ANA_TX_OVRD_OUT_2`, `ANA_TX_PWR_OVRD`, and `ANA_TX_OVRD_CLK` gate or override clocks, data enable, reset, serial enable, MPLLA/MPLLB clock enable, loopback, fast start, RX detect, and data-rate related control.
- `DIG_ANA_TX_TERM_CODE_*`, `ANA_TX_TERM_CODE`, and `ANA_TX_TERM_CODE_CTRL` split termination-code value, update/reset strobes, override enables, and source selection across multiple registers.
- `DIG_ANA_TX_EQ_OVRD_OUT_0` through `_5` split TX equalization controls across load clock, leg pull enables, mux selection, pre/post controls, and leg pull direction.
- `DIG_ANA_STATUS_0` exposes analog status/acknowledgement bits, including TX clock shift ack, RX detect results, loopback state, RX calibration result, scope data, TX DCC calibration result, and EQ mux status.
- `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_ALT_BUS`, and `ANA_TX_OVRD_MEAS` select analog test bus, measurement, pull-up/down, JTAG, and calibration observation paths.
- `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_MISC1`, `ANA_TX_MISC2`, `ANA_TX_SEL_MUX`, `ANA_TX_VREG_CTRL`, and reserved groups expose DCC DAC controls, VREF/rboost/iboost controls, calibration muxing, VREG trim/mode/ring controls, slew/power-gate style bits, and reserved or no-connect fields.

### RAWCMN Common PHY

The `RAWCMN` section defines common digital and always-on PHY control state:

- `DIG_CMN_CTL` exposes `PHY_FUNC_RST`.
- `DIG_MPLLA_OVRD_IN`, `DIG_MPLLB_OVRD_IN`, their bandwidth override value registers, and `SSC_CTL_OVRD_IN_0/1` provide override values/enables for word divide, TX clock divide, div8/div10 clocks, bandwidth, SSC range/clock/enables, and fractional-N controls.
- `DIG_CMN_CTL_1` covers init-cal disable overrides, `RTUNE_REQ`, HDMI mode enable, and TX PWM clock select/enable overrides.
- `DIG_MPLL_STATE_CTL` carries MPLL off-time and A/B state fields; this likely participates in common PLL sequencing.
- `DIG_TX_CAL_CODE`, `DIG_SRAM_INIT_DONE`, `DIG_OCLA`, `DIG_SUP_ANA_OVRD`, ID-code registers, and firmware ID registers expose common calibration/status/debug/identity state.
- `DIG_AON_CMN_RTUNE_RX_VAL_0..7`, `TXDN_VAL_0..7`, and `TXUP_VAL_0..7` expose repeated always-on rtune values. RX values use 6-bit masks; TXDN/TXUP values use 10-bit masks.
- Always-on common control/status groups cover SRAM bootloader start/bypass, PMA/PCS power stability and power enable overrides, monitor valid and analog isolation overrides, supervisor MPLL/refclk force/ack overrides, VREF calibration status, resource request/ack overrides and raw ASIC in/out state, reference-range override, MPLL powerdown time, and external resistor override controls.

### RAWLANE0

The lane 0 block is nearly complete and covers several hardware interfaces:

- `DIG_PCS_XF_TX_*` and `DIG_PCS_XF_RX_*` define PCS-facing TX/RX request, reset, pstate, low-power disable, width, rate, MPLL select/enable, master MPLL state, async/beacon controls, data enable overrides, RX loss threshold, adaptation controls, VCO/ref load values, PCS in/out status, RX adaptation acknowledgement/FOM, lane number, reserved registers, ATE overrides, RX EQ overrides, term-control overrides, and phase-2 calibration fields.
- `DIG_FSM_*` defines FSM override controls, memory address/status monitors, fast-path calibration toggles for RX startup/adapt/AFE/DFE/bypass/reflvl/IQ and continuous calibration/adaptation/data/phase/AFE, common calibration MPLL/RCAL init/done status, fast flags, register/memory locks, TX DCC flags/status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- `DIG_IRQ_CTL_*` defines single-bit IRQ status and clear registers for RX reset/request/rate/pstate/adapt request/adapt disable, lane transceiver mode, RX phase-2 calibration request/disable, RX-to-TX serial loopback, DCC on-demand, TX reset/request, plus two interrupt mask registers.
- `DIG_PMA_XF_*` defines PMA-facing lane/MPLL override in/out, supervisor state, TX/RX request and reset override outputs, async/beacon/loopback/data-enable controls, PMA in status, lane rtune control, MPHY overrides, and RX adaptation override output.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*` expose TX/RX FSM, clock, DCC continuous status, OCLA/UPCS OCLA, RX LOS masking, RX data-enable override, off-canonical continuous status, and adaptation continuous status.
- Later ATE and extended PCS groups split RX/TX ATE overrides into additional registers, including RX/TX data enable, term controls, adaptation enable, I/Q and load values, master MPLL loop state, and TX/RX override outputs.

### RAWLANE1 Start

The lane 1 portion mirrors the earlier lane 0 PCS and FSM layout from `DIG_PCS_XF_TX_OVRD_IN` through `DIG_FSM_FAST_TX_RXDET`, then stops at the comment for `DIG_FSM_FAST_RX_PWRUP`. Its visible fields include TX/RX PCS overrides, PCS in/out status, RX adaptation/FOM, TX pre/main/post direction, lane number, reserved registers, ATE overrides, RX EQ override fields, phase-2 calibration, FSM override/status monitors, and fast RX/TX calibration toggles through `FAST_TX_RXDET`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A register comment names a hardware register.
2. One or more `__SHIFT` macros define bit offsets within that register.
3. Matching `_MASK` macros define the corresponding bit masks.

Runtime behavior is imposed by external driver code that uses these constants for register read/modify/write operations. The visible field names imply hardware state-machine and handshake flows for reset/request/ack, calibration init/done, interrupt status/clear/mask, PLL override enable/value pairs, power-gate enable/stable pairs, and ATE/manual override paths, but those flows are not implemented here.

## Dependencies

This header slice depends on the surrounding generated register definition set for meaning:

- Register address macros with the same register names are expected in sibling DCN 4.1.0 ASIC register headers.
- Driver code must pair each mask with its corresponding shift and must preserve reserved bits during writes.
- The macros are plain preprocessor symbols; there is no type safety, range checking, or automatic masking.
- The lane-specific namespaces are patterned. Lane 1 definitions here depend conceptually on the same register schema as lane 0, but the full lane 1 block continues past this chunk.

## Risks And Gotchas

- The chunk starts mid-register. `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1` has visible masks for fields whose shifts are outside this range. A per-file merge must connect those with the preceding chunk.
- The chunk ends at a register comment. `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP` has no visible shift/mask definitions in this chunk; they begin in the following chunk.
- Reserved and no-connect fields are exported like normal fields. External writers should avoid changing reserved bits unless required by hardware documentation.
- Many override registers use value/enable field pairs. Setting an override value without its enable, or leaving an enable asserted after diagnostic use, can change PHY behavior in hard-to-debug ways.
- IRQ status and clear registers are represented by similarly named one-bit fields. Mixing status, clear, and mask macros can cause lost interrupts or stale interrupt state.
- Repeated lane/common patterns create copy/paste risk: lane 0 and lane 1 names are visually similar but target different hardware lanes.
- Several fields control PHY reset, PLL, clock, calibration, power, and analog measurement state. Incorrect writes can affect link bring-up, calibration convergence, power gating, or debug visibility.

## Unresolved Cross-Chunk References

- Preceding chunk: missing `__SHIFT` definitions and earlier masks for `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1`.
- Following chunk: definitions for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP` and later RAWLANE1 FSM/IRQ/PMA/TX/RX groups.
- External generated headers: register offset/address definitions corresponding to these shift/mask names.
- External driver code: actual register access call sites that define sequencing, polling, locking, and reserved-bit preservation behavior.


### chunk_3213e089b4f8_0048 lines 115263-117690

# Chunk Research: chunk_3213e089b4f8_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 115263-117690

## Scope

This chunk is a generated shift/mask slice for DCN 4.1.0 DPCSSYS CR2 raw-lane register fields. It contains only C preprocessor `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The requested range starts at the first `#define` for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP`; its register comment is immediately before the chunk at line 115262. The range ends inside `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR`: the final reserved mask for that register is on line 117691, outside this chunk.

Within the requested range there are 2,139 visible `#define` lines and 289 visible register-comment lines. The macro API follows the generated AMD register-field convention:

- `REGISTER__FIELD__SHIFT` gives the starting bit position.
- `REGISTER__FIELD_MASK` gives the corresponding bit mask, usually with an `L` suffix.
- `RESERVED_*` fields document unused bit ranges and should generally be preserved by read-modify-write consumers.

## APIs And Data Defined

The public API surface is a large set of preprocessor symbols for bitfield encoding and decoding. These symbols are intended for token-pasting register access helpers and register tables that combine a register name, field name, mask, and shift.

Major visible register families include:

- `DPCSSYS_CR2_RAWLANE1_DIG_FSM_*`, continuing lane 1 fast-calibration and finite-state-machine fields for RX power-up, VCO wait/calibration, common MPLL/RCAL status, continuous RX calibration/adaptation, fast calibration flags, CR lock bits, TX DCC status/flags, OCLA controls, TX EQ update, and RX IQ phase offset.
- `DPCSSYS_CR2_RAWLANE1_DIG_IRQ_CTL_*`, defining lane 1 interrupt status, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, lane RX-to-TX serial loopback enable, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR2_RAWLANE1_DIG_PMA_XF_*`, defining lane 1 PMA transfer-interface override, status, RTUNE, MPHY, TX, RX, and supervisor handoff fields.
- `DPCSSYS_CR2_RAWLANE1_DIG_TX_CTL_*` and `DPCSSYS_CR2_RAWLANE1_DIG_RX_CTL_*`, defining lane 1 TX/RX control FSM enables, clock controls, OCLA/data/clock enables, LOS masking, RX data-enable override counters, and continuous calibration/adaptation status bits.
- `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_*`, defining lane 1 PCS/ATE override fields for RX and TX rate, width, pstate, low-power detect, loopback, loss-of-signal thresholding, VCO/reference load override, master MPLL loop control, RX valid override, and TX data/async-data override.
- `DPCSSYS_CR2_RAWLANE2_DIG_*`, covering a complete lane 2 block in this range: PCS TX/RX input/output and override groups, RX equalization and adaptation indicators, lane number/reserved registers, ATE override input, term-control override/input, RX phase-2 calibration, FSM override/status/fast-calibration groups, IRQ control groups, PMA transfer-interface groups, TX control groups, RX control groups, and PCS/ATE mirror groups.
- `DPCSSYS_CR2_RAWLANE3_DIG_*`, covering lane 3 from PCS TX/RX input/output and override groups through FSM fast-calibration/status fields and most IRQ control fields up to the start of the lane RX-to-TX serial-loopback interrupt-clear register.

The chunk is dominated by repeated lane patterns. Lane 2 and lane 3 largely mirror lane 1 field names with the raw-lane index changed, but the chunk boundaries mean lane 1 and lane 3 are partial while lane 2 is substantially complete.

## Control Flow

There is no runtime control flow in this chunk. The control flow exists in consumers that include `dcn_4_1_0_sh_mask.h`, combine these masks and shifts with matching register offset definitions, and perform MMIO reads or writes.

The usual consuming flow is:

1. A DCN 4.0.1 display component includes this header.
2. Register helper macros paste register and field tokens into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.
3. Driver code composes field values or extracts field values with the generated masks and shifts.
4. The resulting register access configures or observes DPCSSYS CR2 raw-lane PCS, FSM, IRQ, PMA, TX control, and RX control state.

Because these are preprocessor constants, an incorrect value can compile cleanly and only appear as wrong hardware behavior at runtime.

## State And Data Effects

This chunk has no mutable software state and performs no reads or writes by itself. It describes packed hardware register fields that other code may read, write, or preserve.

Hardware state represented by the fields includes:

- Raw-lane FSM state, command override controls, memory address monitor, status monitor, fast RX/TX calibration controls, continuous calibration controls, CR lock bits, DCC status/flags, TX EQ update flag, common calibration status, and RX IQ phase offset.
- Interrupt state for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, lane RX-to-TX serial loopback, DCC on-demand, TX reset/request, plus clear bits and mask bits for the same event families.
- PMA handoff and override state for lane MPLL enables, supervisor state, TX/RX requests/resets, async drive/data enables, data enables, loopback controls, MPHY PWM/termination controls, RTUNE request/ack, and RX adaptation phase-adjust mapping.
- TX and RX control state for lane control FSM enablement, clock enable/select, RX loss-of-signal masking, RX data-enable override timing, off-canonical and adaptation continuous status, and UPCS OCLA data/clock enablement.
- PCS handoff and ATE override state for TX/RX reset/request, pstate, width, rate, low-power detect, MPLL select/enable, master MPLL states, detector request/result, signal-valid/clock-enable indicators, loss-of-signal thresholds, VCO/reference load values, equalizer settings, adaptation request/ack/FOM, TX/RX termination controls, and RX phase-2 calibration request/ack.

Names ending in `*_STATUS`, `*_MON`, `*_ACK`, `*_OUT`, `*_IN`, `*_DONE`, `*_RESULT`, or `*_FOM` are likely status or handoff observations by naming, while names ending in `*_OVRD_VAL`, `*_OVRD_EN`, `*_CLR`, `*_MSK`, `*_CTL`, or `*_REQ` are likely control or side-effect fields. The header does not encode access permissions, reset values, or write-one-to-clear semantics, so those must be verified in consumers or hardware documentation.

## Dependencies

- Direct in-tree include users of `dcn_4_1_0_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`.
- Absolute register addresses are not defined in this chunk. The matching DPCSSYS raw-lane offsets are visible in generated `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/*_offset.h` files, for example lane 1 `FAST_RX_PWRUP` at `0x312f`, lane 2 `PCS_XF_TX_OVRD_IN` at `0x3200`, and lane 3 `IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` at `0x3356` in several DPCS offset headers.
- Runtime access depends on AMD display/amdgpu MMIO helper macros and register table definitions outside this header.
- The file is generated from an ASIC register database. The source-of-truth for field meanings, reset values, side effects, and access permissions is external to this chunk.
- Neighboring chunks in the same oversized header provide the immediately preceding lane 1 definitions and the continuation of lane 3 after this interrupt-clear register.

## Risks And Invariants

- Numeric fidelity is the key invariant. A single wrong shift or mask can corrupt unrelated bits in a packed 16-bit hardware register while still compiling.
- The lane index is part of the API. Lane 1, lane 2, and lane 3 symbols are not interchangeable unless higher-level code deliberately aliases or maps them.
- Many names are nearly identical across lane instances and across status, clear, mask, and override registers. Search/replace errors can target the wrong lane, the wrong interrupt register, or the wrong direction of a PCS/PMA handoff.
- `*_OVRD_VAL` and `*_OVRD_EN` fields must be paired correctly by consumers. Setting an override value without its enable may have no effect; setting the enable with a stale value may force an unintended PHY state.
- Interrupt status, clear, and mask fields have similar names but different side effects. Consumers must not treat `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields as equivalent.
- Reserved masks are part of the generated layout. Consumers should preserve reserved bits unless hardware documentation explicitly states that a full overwrite is safe.
- The chunk contains partial register definitions at both boundaries, so chunk-local completeness checks can produce false positives unless neighboring lines are included.

## Unresolved Cross-Chunk References

- The register comment for `DPCSSYS_CR2_RAWLANE1_DIG_FSM_FAST_RX_PWRUP` is on line 115262, immediately before this chunk. The chunk begins with that register's first shift definition at line 115263.
- The lane 1 FSM fast TX common-mode and RX-detect definitions, plus earlier lane 1 PCS/FSM setup fields, are outside this chunk and are needed to reconstruct the complete lane 1 raw-lane block.
- The final reserved mask for `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` is on line 117691, immediately after this chunk. Later lane 3 IRQ fields such as `DCC_ONDMD_IRQ`, `TX_RESET_IRQ`, and `TX_REQ_IRQ` also continue after the requested range.
- Absolute register address selection and instance routing are unresolved here and require the generated DPCS offset headers plus the DCN 4.0.1 register-access tables.
- Read/write permissions, reset values, sequencing requirements, and write-one-to-clear behavior are not encoded in this header slice and must be resolved from driver usage or hardware register documentation.


### chunk_ea26930afa83_0049 lines 117691-120163

# Chunk Research: chunk_ea26930afa83_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 117691-120163

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header segment. It defines preprocessor constants for DPCSSYS CR2 raw lane and raw always-on lane bitfields. The range contains 2,473 source lines, about 2,113 `#define` entries, and 360 register comment anchors.

The chunk begins in the tail of the preceding `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` definition: line 117691 is only the reserved mask for that register, while the register comment and other fields are in the previous chunk. The chunk ends at `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR__ADDR_MASK`; subsequent fields for `RAWAONLANE3` continue in the next chunk.

## APIs And Exports

The public surface is entirely C preprocessor macros used by AMDGPU/DC register access code. Each register field is exported as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The constants are literal bit offsets and masks, mostly 16-bit masks with `L` suffixes such as `0x0001L`, `0x00FFL`, `0xFFFFL`, and reserved masks such as `0xFFFEL`. No functions, structs, enums, inline helpers, or executable APIs are introduced.

Primary register groups covered:

- `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_*`: IRQ status/clear fields for DCC on-demand, TX reset, TX request, and the tail of RX-to-TX serial loopback clear.
- `DPCSSYS_CR2_RAWLANE3_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and status interfaces, including MPLL state, TX/RX request/reset override, async controls, loopback enables, PMA data enables, RTUNE request/ack, MPHY PWM/termination controls, and RX adaptation phase-adjust override.
- `DPCSSYS_CR2_RAWLANE3_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM timing, clock delay, DCC/offcan/adaptation status, LOS masking, data-enable override, and OCLA/UPCS observation fields.
- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_*`: PCS/ATE override fields for RX/TX power, de-emphasis, data/clock valid, lane reset, bitlock/comma signals, polarity inversion, beaconing, refclk routing, MPLL loop master, and related test/control paths.
- `DPCSSYS_CR2_RAWAONLANE{0,1,2,3}_DIG_*`: repeated always-on lane definitions for analog front-end/adaptation/DFE/calibration/control state. Lane 3 is included through TX DCC bank address only in this chunk.

The repeated RAWAON lane blocks define the same shape for lanes 0, 1, 2, and part of 3: AFE offsets, RX adaptation IQ/FOM/ATT/VGA/CTLE/DFE taps, DFE references and data/bypass/error offsets, RX phase adjustment, MPLL coarse tune/status/disable, init power-up completion, fast flags, common calibration status, TX/RX disable overrides, RX LOS/signal-detect controls, RX PMA signal/squelch/vref/termination overrides, RX signal-detect calibration codes, generic calibration codes, RX DCC calibration code banks, TX DCC bank address/data/control, MPLL background control, firmware config words, lane transceiver mode fields, RX signal-detect config, TX DCC config, and TX/RX DCC/bypass controls.

## Control Flow

There is no runtime control flow in this chunk. The apparent structure is generated data layout:

1. A register comment anchor names the hardware register.
2. One or more `__SHIFT` macros assign bit positions.
3. Matching `_MASK` macros assign bit masks.
4. Reserved fields document unused or hardware-reserved bit ranges.

Driver control flow occurs elsewhere when these macros are consumed by register read/modify/write helpers. This chunk only supplies the bitfield contract those helpers rely on.

## State Semantics

The macros describe hardware state rather than software-owned memory. Important state classes visible here:

- IRQ state and clear bits for lane 3 TX/DCC events. Status fields and `*_CLR` fields are separate, so call sites must use the correct register for observation versus acknowledgement.
- PMA transfer override state with paired value/enable bits, for example `*_OVRD_VAL` plus `*_OVRD_EN`. These pairs gate whether software-provided values replace PMA/PCS signals.
- TX/RX reset, request, async, data-enable, beacon, loopback, and DWORD clock sync controls for raw lane 3.
- RX adaptation and calibration state: ATT/VGA/CTLE/DFE tap codes, phase adjustment maps, adaptation done flags, fast/skip calibration flags, and DCC calibration banks.
- Analog/front-end state: AFE/CTLE offsets, slicer controls, RX termination, vref generation, signal-detect HF/LF outputs, signal-detect filtering, and LOS masking.
- Firmware/configuration words represented as full-width fields (`DATA`, `FW_CONFIG`, `FW_CALIB`) with limited semantic detail in this generated header.
- Reserved bit ranges. Many registers occupy only low bits while the upper bits are reserved; preserving these bits during writes is likely required unless the hardware programming guide says otherwise.

## Dependencies

This file depends on external register address/offset headers to pair these shift/mask definitions with actual MMIO register indices. Cross-search shows matching offset macros in DPCS offset headers, for example `ixDPCSSYS_CR2_RAWLANE3_DIG_PMA_XF_TX_OVRD_OUT`, `ixDPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR`, and related RAWAON registers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/*_offset.h`. The DCN-specific consumer code is not visible in this chunk.

The chunk is also structurally dependent on adjacent generated chunks:

- Previous chunk owns the complete definition for the register whose final reserved mask appears at line 117691.
- Next chunk owns the continuation after `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR`, including likely TX DCC data/control and the rest of the RAWAONLANE3 block.

## Risks

- Boundary truncation risk: line 117691 is a single field from a register whose context is outside this chunk, and line 120163 ends before the RAWAONLANE3 block is complete.
- Generated-header drift risk: these macros must match hardware register specs and corresponding offset headers exactly. Manual edits would be high risk because field shifts and masks are consumed by low-level register programming.
- Width-format inconsistency: nearby ASIC headers sometimes use zero-extended masks such as `0x0000FFFFL`, while this DCN chunk mostly uses shorter 16-bit forms such as `0xFFFFL`. They are numerically equivalent for these fields but text-based tooling must not assume fixed hex width.
- Reserved-bit write risk: many registers define large reserved masks. Consumers that build full register values without preserving reserved bits could disturb undocumented hardware behavior.
- Override-pair risk: value bits are often adjacent to enable bits. Setting a value without the corresponding enable, or enabling an unintended stale value, can change PHY behavior, training, loopback, or calibration state.
- Repetition risk: RAWAON lane blocks are near-identical across lanes 0-3. Copy/paste or generated mismatches in one lane could be hard to spot by inspection and should be validated mechanically against the generator or hardware database.

## Unresolved Cross-Chunk References

- Full `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_LANE_RX2TX_SER_LB_EN_IRQ_CLR` definition starts before line 117691 and must be merged from the previous chunk.
- `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_ADDR` starts at lines 120161-120163, but the surrounding RAWAONLANE3 TX DCC and firmware/control registers continue after this chunk.
- Consumers that combine these masks with `ix...` register offsets are outside this chunk; this report can identify macro names but not the runtime call paths that program them.
- The semantic meaning of many calibration/data fields (`DATA`, DCC code banks, fast flags, firmware config words) is not derivable from the generated mask names alone and requires hardware documentation or nearby driver usage.


### chunk_4220addbc7e0_0050 lines 120164-122580

# Chunk Research: chunk_4220addbc7e0_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 120164-122580

## Scope

This chunk is a generated-style section of the DCN 4.1.0 shift/mask header. It exports preprocessor constants for bit offsets and bit masks of `DPCSSYS_CR2` PHY/display-port clock-system registers. There are no functions, structs, enums, storage objects, inline helpers, executable statements, or conditional compilation blocks in this requested line range.

The visible range contains 2,165 `#define` lines and 252 register comment markers. It is almost entirely paired `__SHIFT` and `_MASK` constants; within this exact chunk there are 1,083 shift constants and 1,082 mask constants because the final register begins at line 122579 and only its first shift definition is visible before the chunk ends.

The chunk begins with the tail of `DPCSSYS_CR2_RAWAONLANE3` digital DCC, MPLL, signal-detect, firmware, lane-mode, and TX/RX DCC register fields. It then covers a large generic `DPCSSYS_CR2_RAWAONLANEX` lane template for RX adaptation/calibration, TX/RX DCC, signal detection, overrides, and common calibration state. The middle and later sections cover `DPCSSYS_CR2_SUPX` supervisor, MPLLA/MPLLB, analog, RTUNE, bandgap, clock/reset, and power-control field maps. The final section starts `DPCSSYS_CR2_LANEX` ASIC-facing lane, TX, and RX override/input/output fields and ends immediately after `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT__TX_ACK__SHIFT`.

## APIs And Data Defined

The exported API is the macro naming convention:

- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a hardware register field.
- `DPCSSYS_CR2_<BLOCK>_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.
- Register comment markers such as `//DPCSSYS_CR2_SUPX_DIG_MPLLA_OVRD_IN_0` group generated field macros by hardware register.

Major register families visible in this chunk:

- `RAWAONLANE3` tail registers: TX DCC bank data/control/config, MPLL bandgap control, signal-detect override/input, firmware memory/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect filter counters/hold, and TX/RX DCC AC-cap bypass fields.
- `RAWAONLANEX` RX adaptation and calibration fields: AFE/CTLE IDAC offsets, IQ/adaptation FOM, DFE phase/data/bypass/error offsets, even/odd reference levels, phase-adjust tables, MPLLA/MPLLB coarse tune, init power-up done, ATT/VGA/CTLE/DFE tap adaptation values, slicer control, common MPLL/RCAL status, generic adaptation control words, and MPLL disable flags.
- `RAWAONLANEX` fast/control/override fields: `FAST_FLAGS` and `FAST_FLAGS_2` expose fast/skip controls for RX startup, adaptation, AFE/DFE/bypass/reference/IQ calibration, supervisor, TX common mode/RX detect, RX power/VCO, continuous calibration/adaptation, DCC, VPHUD/VREF, RTUNE skip, and signal-detect calibration. TX/RX disable overrides, LOS masking, signal-detect filter control, RX PMA SQ/VREF/termination/signal-detect overrides, RX signal-detect calibration/code, VREFGEN enable, calibration code readbacks, and RX DCC ICM/IDF/QCM/QDF code pairs are also defined.
- `SUPX` digital PLL and clock fields: ID code halves, reference clock override, MPLLA/MPLLB div-clock and HDMI-clock overrides, MPLLA/MPLLB enable/divider/multiplier/SSC/PMIX/FRACN/clock-sync overrides, SSC peak/stepsize fragments, fractional quotient/remainder/denominator values, charge-pump override fields, supervisor override input/output, prescaler controls, level overrides, ASIC input mirrors, bandgap enable, PMA version ID, and PLL charge-pump ASIC inputs.
- `SUPX` analog PLL and supervisor fields: prescaler control, RTUNE analog control, bandgap controls, switch/power measurement, pre-regulator controls, VREFGEN force/probe, many paired MPLLA/MPLLB analog misc/override/ATB/control registers, VREG, output clock, lock, CP/PFD/divider/SPO/DAC/PMIX controls, and analog output override/status fields.
- `SUPX` MPLL power-control fields: nearly symmetric MPLLA/MPLLB `MPLL_PWR_CTL` override, status, DAC max range, lock/stable timers, gearshift/preset timers, PCLK stable/disconnect timers, calibration override, analog DAC output, and SSC spread-type fields.
- `SUPX` clock/reset and RTUNE fields: bandgap and reference power-up timers, VPHUD reference controls, RTUNE enable/fast/calibration config, RTUNE status, RX/TXDN/TXUP set values and status, RTUNE timing counters, and TX calibration codes.
- `LANEX` ASIC-facing lane/TX/RX fields: lane loopback override/input, TX override groups for request/P-state/rate/width/MPLLB select/data enable, nyquist/disable/beacon/main cursor/async drive/VREG bypass, pre/post cursor and HDMI mode, clock ready/RX detect/invert/LPD/DC-coupling/FIFO/MPHY controls, reset/IBOOST/RBOOST/transceiver mode/DCC bypass, TX ACK output, RX override groups for request/data/P-state/rate/width, CDR load/VCO/load, track/SSC/align/clock-shift/disable, LPD/invert/adaptation/termination/DCC bypass, reset/IQ phase adjust, EQ ATT/AFE/CTLE/DFE controls, RX ACK/adaptation/asynchronous/SQ weakkeep output, and ASIC TX input mirrors.

Most registers in this section are 16-bit field maps. Many fields are single-bit enables, overrides, status bits, or reserved ranges. Multi-bit fields encode values such as PLL multipliers/dividers, SSC peak/stepsize fragments, charge-pump proportional/integral controls, reference/level settings, DFE/CTLE/VGA/adaptation values, RX/TX rate and width, cursor levels, RTUNE set/status values, timing counters, analog control codes, and debug/test bus selections.

## Control Flow

There is no runtime control flow in this chunk. The header has no executable branches, loops, helper macro bodies, include decisions, or register access sequencing in the requested range.

The only ordering is register-map order:

1. Finish `RAWAONLANE3` lane-local always-on digital field definitions for DCC, MPLL, signal detect, firmware config, transceiver mode, and RX/TX DCC bypass.
2. Define the lane-generic `RAWAONLANEX` adaptation, calibration, fast-path, common calibration, override, signal-detect, DCC, firmware, and mode fields.
3. Define `SUPX` supervisor digital fields for reference clocks, MPLLA/MPLLB programming, PLL spread spectrum/fractional/charge pump parameters, override/ASIC input mirrors, and level/prescaler state.
4. Define `SUPX` analog and PLL power-control fields for bandgap, RTUNE, VREF/pre-regulators, MPLLA/MPLLB analog controls, MPLL power state, timers, calibration, and spread-type controls.
5. Define `SUPX` clock/reset and RTUNE timing/status/calibration fields.
6. Start `LANEX` ASIC-facing lane/TX/RX override and input/output field maps, ending in the first field of `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`.

Runtime sequencing, MMIO addressing, polling, reset delays, write-one-to-clear behavior, and legal programming order are external to this header and live in AMDGPU/DCN display code plus the generated offset headers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate software state, acquire locks, or emit code by itself.

The constants indirectly affect hardware state when consumers combine them with register offsets and register access helpers. The represented hardware surfaces can control or observe:

- RX adaptation and calibration state, including AFE/CTLE/VGA/DFE values, phase/IQ adjustment, slicer control, DCC calibration codes, adaptation completion, FOM, and signal-detect calibration.
- Lane override paths for TX/RX disable, reset, request, data enable, low-power detect, inversion, rate, width, transceiver mode, termination, DCC AC-cap bypass, loopback, and ACK/status outputs.
- Supervisor PLL configuration for MPLLA/MPLLB enable, divider, multiplier, SSC, FRACN, charge-pump, PMIX, clock-sync, HDMI/div clocks, output enables, reset, calibration, lock state, timers, and analog DAC/status values.
- Bandgap, reference clock, VPHUD, VREF, RTUNE, prescaler, and analog test/measurement controls.
- Fast-path and skip controls that can bypass or accelerate RX/TX calibration and power-up sequences.

Incorrect masks or shifts in this range would usually compile if macro names still exist, but consumers could write or read the wrong bit field. The likely failure modes are misprogrammed PLLs, failed link bring-up, stuck signal-detect or RTUNE handshakes, broken lane power/reset sequencing, incorrect adaptation values, or accidental writes into reserved fields.

## Dependencies

Visible and inferred dependencies:

- This header supplies field layout only. Corresponding `DPCSSYS_CR2_*` register address macros are expected in a sibling generated offset header for DCN 4.1.0, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`.
- AMD display/register access code depends on the generated split between offset macros and shift/mask macros. Consumers generally use these constants with DCN register helpers that compose read-modify-write values from `<FIELD>__SHIFT` and `<FIELD>_MASK`.
- The repeated MPLLA/MPLLB and override/value-enable patterns imply a register database generator and hardware specification as external dependencies. The source shows bit positions and masks but not reset values, access type, write-one-to-clear semantics, timing requirements, or legal value ranges beyond field width.
- Cross-lane consistency depends on adjacent generated sections for lane-specific `RAWAONLANE0-3`, generic `RAWAONLANEX`, and later `LANEX` fields. This chunk cannot verify the full replicated map by itself.
- Many fields interact with physical link-training, PLL, calibration, RTUNE, and analog control flows implemented elsewhere in the AMDGPU/DCN driver stack.

## Risks And Invariants

- Boundary risk: line 120164 begins at a complete register comment for `DPCSSYS_CR2_RAWAONLANE3_DIG_TX_DCC_BANK_DATA`, but the broader `RAWAONLANE3` section started in an earlier chunk. Earlier lane3 RX/TX fields are outside this range.
- Boundary risk: line 122580 ends immediately after `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT__TX_ACK__SHIFT`; the matching `TX_ACK_MASK` and any following fields continue in the next chunk.
- The generated invariant is that each non-boundary field should have a compatible `__SHIFT` and `_MASK` constant. This exact chunk has one more shift than mask because the final register is split by the chunk boundary.
- `OVRD_VAL` and `OVRD_EN` fields usually appear in pairs. Confusing value and enable bits can silently leave hardware in normal mode or force an unintended override.
- Many MPLLA/MPLLB register sets are mirrored with only the `A`/`B` suffix changed. Copy/paste or generator drift could target the wrong PLL instance while preserving plausible names and widths.
- Reserved fields are explicitly defined with masks. Consumer read-modify-write paths should preserve reserved bits unless the hardware programming model explicitly allows full-register writes.
- Fast/skip controls and PLL/RTUNE/analog override controls are high-risk hardware knobs; an incorrect field selection could bypass calibration, shorten required waits, force clocks/resets, or destabilize link bring-up.
- Multi-bit fields such as PLL multipliers/dividers, SSC peak/stepsize, charge-pump values, RTUNE codes, cursor levels, EQ/adaptation values, rate, width, and timing counters require callers to range-check values before shifting. These macros do not enforce valid values.
- Similar names such as `ASIC_IN`, `OVRD_IN`, `OVRD_OUT`, `STAT`, `SET_VAL`, and `*_CODE` indicate different data directions and semantics. The macros do not encode whether a register is read-only, write-only, sticky, or write-one-to-clear.

## Unresolved Cross-Chunk References

- Earlier `DPCSSYS_CR2_RAWAONLANE3` lane fields are outside this chunk, so this report only covers the tail of that lane-specific generated block.
- The complete `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT` definition continues after line 122580, including at least the matching mask for `TX_ACK`.
- Later `LANEX` ASIC TX/RX output/input fields after `TX_ASIC_OUT` are outside this range.
- Register offsets, base addresses, instance selection, and include guards are not visible in this chunk.
- Hardware access semantics, reset values, required programming sequences, and legal encoded values must be resolved from generated offset metadata, hardware register documentation, and consumer driver code outside this line range.


### chunk_2ea5da2cc76a_0051 lines 122581-124984

# Chunk Research: chunk_2ea5da2cc76a_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 122581-124984

## Scope

This chunk is a generated-style AMD DCN 4.1.0 ASIC register bitfield header. It exposes preprocessor constants, not functions or executable logic. The visible API is a set of `#define` symbols named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The line window contains 2,404 source lines, including 2,169 macro definitions and 235 register-section comments. All visible masks are 16-bit register-field masks with `L` suffixes. Fields are primarily under `DPCSSYS_CR2_LANEX_*` and `DPCSSYS_CR2_RAWLANEX_*`, covering DisplayPort/PHY lane control, RX/TX power sequencing, analog override, PCS crossbar, and lane FSM status/control.

## API Surface

The macros form a register-field API for low-level AMD display/PHY code that needs to construct, mask, or decode register values. Consumers are expected to combine a field value shifted by `__SHIFT` with the matching `_MASK`, or to mask-and-shift a readback value.

Major register groups visible in this chunk:

- `DPCSSYS_CR2_LANEX_DIG_ASIC_*`: ASIC-facing RX/TX handshake and override fields. The chunk starts mid-register for `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`, then defines RX input fields such as `RESET`, `INVERT`, `DATA_EN`, `REQ`, `LPD`, `PSTATE`, `RATE`, `WIDTH`, `ADAPT_AFE_EN`, `ADAPT_DFE_EN`, and `CDR_TRACK_EN`. It also exposes RX EQ, CDR/VCO load values, RX ACK/VALID/adaptation status, TX override routing, and OCLA enable bits.
- `DPCSSYS_CR2_LANEX_DIG_TX_PWRCTL_*`: TX power-state and timing fields for `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timers and TX DCC DAC bank/control/address/ack registers. Common power-state fields include analog refgen, VCM hold, analog clock, word clock, reset, serial enable, digital clock, data enable, RX detect, and DCC compensation calibration enable. `P2` additionally exposes `TX_P2_ALLOW_VBOOST`.
- `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_*`: RX power-state fields for `P0`, `P0S`, `P1`, and `P2`, with AFE enable, clock regulator enable, clock enable, deserializer enable, CDR enable, VCO frequency/calibration resets, continuous calibration enable, and digital clock enable. RX power-up timing registers cover AFE enable timing, clock timing, CDR timing, and related waits.
- `DPCSSYS_CR2_LANEX_DIG_RX_VCOCAL_*` and `DPCSSYS_CR2_LANEX_DIG_RX_CDR_*`: VCO calibration control/status and CDR control/status fields, including frequency tune/load, calibration requests, calibration done/status bits, PI/phase-related control, DPLL frequency, and frequency bounds.
- `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status. This includes adaptation timing/config registers `ADPT_CFG_0` through `ADPT_CFG_9`, CTLE/VGA/ATT/DFE enable and threshold fields, DFE tap mu/thresholds, reset controls, status readback for ATT/VGA/CTLE/DFE tap codes, slicer controls, VDAC offsets, DAC control selection, and CR bank address/data fields.
- `DPCSSYS_CR2_LANEX_DIG_RX_STAT_*`: RX statistics/pattern matching controls and counters. Visible fields include sample count load/start/stop, data mask, pattern A/B masks and values, correlation/stat source selection, counter enables, clock enable, valid-loss clear/control, seven `STAT_CNT_*` registers, and calibration compare-clock control.
- `DPCSSYS_CR2_LANEX_DIG_MPHY_*`: MPHY RX PWM, LS termination, and PWM clock stable count control fields.
- `DPCSSYS_CR2_LANEX_DIG_ANA_*`: Digital-to-analog override output definitions. These cover TX analog override, TX termination code and clock override, TX EQ override pieces, RX control/power/VCO/calibration/DAC/slicer/IQ override fields, analog status, MPHY override, signal-detect override, TX DCC DAC override, and secondary TX override fields.
- `DPCSSYS_CR2_LANEX_ANA_*`: Direct analog lane fields for TX and RX. TX groups include override measurement, power override, alternate bus, ATB measurement selection, DCC DAC/control, termination code/control, override clock, misc registers, mux selection, VREG control, and reserved registers. RX groups include clocking, CDR/deserializer, slicer control, power control, signal detect, calibration, ATB/regref/measurement, VDAC range, CDR VREG, and VREG control.
- `DPCSSYS_CR2_RAWLANEX_DIG_PCS_XF_*`: Raw-lane PCS crossbar TX/RX input, override, output, adaptation, lane-number, ATE, termination, EQ override, phase calibration, and status fields. These mirror or bypass lane control signals such as reset, request, PSTATE, LPD, width, rate, MPLL selection/enable, DETRX request/result, RX data enable, adaptation request/continuous/off-cancel, VCO/ref load overrides, and TX/RX termination controls.
- `DPCSSYS_CR2_RAWLANEX_DIG_FSM_*`: Raw-lane FSM override and status fields. This includes FSM jump address/enables, command start, override enable, break, memory address monitor, FSM state/status bits, and many one-bit fast-path enable/status registers for RX startup, RX adapt/calibration, AFE/DFE, bypass, ref-level, IQ, supervisor, TX common mode/RX detect, RX power-up, VCO wait/calibration, CMN calibration MPLL status, and continuous RX calibration/adaptation/data/phase flows.

## Control Flow

There is no executable control flow in this chunk. The closest visible control-flow representation is encoded as hardware-control bitfields:

- Request/acknowledge handshakes: fields such as `REQ`, `ACK`, `VALID`, `DETRX_REQ`, `DETRX_RESULT`, `ADAPT_REQ`, `PH2_CAL_REQ_VAL`, and `PH2_CAL_ACK_VAL` describe hardware state-machine synchronization points.
- Override enable/value pairs: many registers follow a `*_OVRD_VAL` plus `*_OVRD_EN` pattern. Software control flow outside this header likely writes the value field first and asserts the enable field to bypass normal hardware sequencing.
- FSM override controls: `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, `FSM_OVRD_EN`, and `FSM_BREAK` indicate an externally controlled lane FSM path, but the actual sequencing logic is not present in this header.
- Fast-path one-bit controls/statuses: `FAST_RX_*`, `FAST_TX_*`, and `FAST_SUP` fields look like compact knobs or status flags for calibration/power-up microsequences, but this chunk only names their bit positions.

## State Exposed

This chunk exposes the following hardware state categories:

- Lane protocol and link state: `PSTATE`, `LPD`, `RATE`, `WIDTH`, `RESET`, `REQ`, `ACK`, `VALID`, `DATA_EN`, `INVERT`, `DISABLE`, `ALIGN_EN`, and lane master/other-lane synchronization fields.
- TX power and analog state: TX analog refgen, VCM hold, clock enables, reset, serial/data enable, RX detect permission, vboost permission, DCC compensation calibration, TX termination, TX EQ pre/post/main-style controls, drive source, data rate, div4, MPLL clock enables, and override enables.
- RX power and analog state: AFE/clock/CDR/deserializer enables, VCO frequency/calibration reset, continuous calibration, RX data rate, RX DFE/adaptation enables, slicer controls, CDR/VCO tuning, signal detect, RX termination, RX scope/calibration muxes, DAC controls, and VREG/ATB measurement fields.
- Equalization/adaptation state: CTLE, VGA, attenuation, DFE tap thresholds, mu settings, saturation counters, adaptation reset bits, adaptation status codes, DFE tap readback, and IQ adjustment controls.
- CDR/VCO/DPLL state: CDR tracking, CDR SSC, VCO low-frequency flags, reference/VCO load values, VCO calibration controls, DPLL frequency and bounds, and CDR status/readback fields.
- Test/diagnostic state: LBERT TX/RX mode and error fields, RX statistics and pattern matching counters, ATE override fields, OCLA RX dword clock/data enable, analog ATB measurement fields, and FSM monitors.
- Reserved/NC state: many registers expose `RESERVED_*` or `NC*` masks. These are part of the register layout but should not be treated as functional API unless another source defines their semantics.

## Dependencies

This header chunk has no local includes, types, functions, or data definitions. Its dependencies are implicit:

- C preprocessor availability for macro expansion.
- Register address definitions in companion headers, likely the corresponding DCN 4.1.0 offset/header files, because this chunk only defines field shifts and masks.
- Register access helpers elsewhere in the AMD DRM display driver that know how to apply `*_SHIFT` and `*_MASK` constants to hardware reads/writes.
- Hardware/firmware documentation for the semantic meaning and legal values of multi-bit fields such as `PSTATE`, `RATE`, `WIDTH`, `TX_ANA_DATA_RATE`, `CTLE_*`, `DFE_*`, `VCO_*`, `MPLL*`, `FSM_STATE`, and the many calibration timing/count fields.

## Risks

- Partial chunk boundaries: the chunk begins inside `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`, so its first visible lines lack the register comment and the `TX_ACK__SHIFT` definition likely appears in the previous chunk. The chunk also ends at the comment for `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`, before that register's field definitions.
- Reserved-bit misuse: many masks cover `RESERVED_*` and `NC*` regions. Code that blindly writes full 16-bit values could alter reserved hardware state unless it preserves or masks those bits according to the hardware programming guide.
- Value width assumptions: multi-bit fields vary widely in width, including split logical values such as `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, or TX EQ controls split across multiple registers. Consumers must not infer width solely from field names.
- Handshake ordering risk: request/ack/status fields are visible, but ordering, polling, timeout, and clear semantics are not represented here. Incorrect sequencing in consumers can cause stuck lane state machines or missed status transitions.
- Override enable/value pairing risk: numerous fields expose both override value and override enable bits. Enabling an override with stale value bits, or clearing an override without restoring normal hardware sequencing, can affect link training, calibration, power, or signal integrity.
- Generated-header drift: this file likely mirrors ASIC register metadata. Manual edits or cross-version reuse of similarly named masks from another DCN revision would be high risk.
- Naming inconsistencies: this chunk includes spellings such as `SHIFT_MASTER_LANE_ORVD_EN` and `SQ_CTRL_TRESH_REG`. These may be generated names and should not be "corrected" in consumers without checking all references.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`: only trailing fields are visible at lines 122581-122585. The preceding field definitions and section comment are outside this chunk.
- `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`: only the section comment appears at line 124984. Its `__SHIFT` and `_MASK` definitions are outside this chunk.
- Register addresses are not present in this `_sh_mask.h` chunk. Any code-level mapping from these masks to MMIO offsets must be resolved in adjacent generated register headers.
- Semantic enum values for multi-bit fields are not present. The chunk defines locations and masks only, not legal values, reset values, read/write permissions, or side effects.
- Control logic that uses the handshakes, power-state fields, calibration fields, and FSM controls is outside this header and must be researched in the AMD DCN driver source that includes this file.


### chunk_3c02fc3857ab_0052 lines 124985-127385

# Chunk Research: chunk_3c02fc3857ab_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 124985-127385

## Scope

This chunk is a generated shift/mask slice for DCN 4.1.0 DPCSSYS PHY register fields. It contains C preprocessor `#define` constants and register-name comments only; there are no functions, types, conditionals, or executable statements.

The range starts inside the tail of `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`, then covers the rest of the CR2 raw-lane digital FSM/IRQ/PMA/PCS/TX/RX control field definitions visible in this slice. At line 125590 it switches to `addressBlock: dpcssys_cr3_rdpcstxcrind`, covering CR3 supervisor digital/analog/MPLL/RTUNE fields and the beginning of CR3 lane-0 ASIC/TX power-control fields. It ends mid-register at `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`, after `TX_P1_ALLOW_RXDET__SHIFT` and before that register's remaining shifts and masks.

Within the requested range there are 2,177 visible `#define` lines and 221 visible register/address-block comment lines. The local API convention is:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask, usually for a 16-bit indirect register and usually with an `L` suffix.
- `RESERVED_*`, `NC*`, and similarly named fields document unused or not-connected bit ranges that consumers should preserve unless hardware documentation says otherwise.

## APIs And Data Defined

The public surface is a large set of preprocessor symbols for bitfield encoding/decoding. These symbols are intended to be paired with generated register offset definitions and AMD display/amdgpu register access macros that paste register and field names together.

Major visible register families include:

- CR2 raw-lane FSM and calibration status: `FAST_RX_CONT_AFE_CAL`, `FAST_FLAGS`, `CR_LOCK`, `TX_DCC_FLAGS`, `TX_DCC_STATUS`, `OCLA`, `TX_EQ_UPDATE_FLAG`, `CMNCAL_RCAL_STATUS`, and `RX_IQ_PHASE_OFFSET`.
- CR2 raw-lane IRQ controls: request/status/clear bits for RX reset, RX request, RX rate, RX pstate, RX adapt request/disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request, plus `IRQ_MASK` and `IRQ_MASK_2`.
- CR2 PMA transfer (`DIG_PMA_XF_*`) fields: lane/supervisor override inputs and outputs, TX/RX PMA interface status, lane rtune request/ack, MPHY PWM/term overrides, and RX adaptation IQ phase adjust override.
- CR2 TX/RX control fields: TX FSM timing and allow-rxdet controls, TX clock selection and async beacon wait, DCC continuous status, OCLA debug enables, RX control FSM enable, LOS mask count, RX data-enable override timing, off-cancel/adapt continuous status, and UPCS OCLA enables.
- CR2 PCS/ATE override fields: RX/TX ATE override inputs for rate, width, pstate, LPD, loopback, MPLL selection/enables, async/beacon data, detect-RX request, vboost, iboost, LOS threshold, adaptation request/continuous modes, VCO/ref load value overrides, RX valid override, TX data/async-data override, and master MPLL loop enables.
- CR3 supervisor digital fields: IDCODE low/high, reference clock and bandgap overrides, MPLLA/MPLLB divider and HDMI clock overrides, MPLLA/MPLLB programming overrides, SSC peak/step fields, charge pump overrides, supervisor and prescaler overrides, supervisor override outputs, level overrides, ASIC input mirrors, PMA version ID, MPLL power-control state/timers/calibration/DAC/SSC spread controls, clock/reset timing, RTUNE configuration/status/set/stat registers, and analog override outputs.
- CR3 supervisor analog fields: prescaler, rtune, bandgap, power-measure switch, pre-regulator/vref controls, MPLLAB misc/override/ATB/VREG/outclk/lock/CTR/PMIX controls for MPLLA and MPLLB.
- CR3 lane-0 fields: lane override, TX override input groups 0-5, TX override outputs, RX override output, lane ASIC input, TX ASIC inputs/outputs, RX ASIC output, and TX pstate definitions for `P0`, `P0S`, and the beginning of `P1`.

The chunk includes many paired override value and override enable fields, such as `*_OVRD_VAL` plus `*_OVRD_EN`, `*_OVR_VAL` plus `*_OVR_EN`, and output override groups with an `OVRD_SEL` or per-signal enable. Correct use depends on writing both the intended value and the matching enable/select bit.

## Control Flow

There is no direct runtime control flow in this chunk. It influences control flow only through consumers that include the generated sh/mask header, combine these field constants with generated register offsets, and perform MMIO or indirect-register read/modify/write operations.

Typical consuming flow is:

1. DCN 4.1.0 display code includes `dcn_4_1_0_sh_mask.h` with the relevant offset and register access headers.
2. Register helper macros paste symbolic register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` symbols.
3. Driver code uses the shifts and masks to compose, extract, or preserve bitfields in packed hardware registers.
4. Hardware state changes occur in the DPCSSYS PHY: CR2 raw lane FSM/IRQ/PMA/PCS logic, CR3 supervisor PLL/analog/RTUNE logic, and CR3 lane-0 TX/RX control paths.

Because the constants are compile-time macros, a wrong field value usually compiles cleanly and fails only as incorrect hardware programming.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. It describes mutable hardware state addressed elsewhere.

Hardware state represented in this slice includes:

- CR2 fast calibration flags, common RCAL status, TX DCC status, register/memory lock controls, and RX IQ phase offset.
- CR2 interrupt pending, clear, and mask state for RX/TX requests, resets, pstate/rate changes, adaptation transitions, loopback, phase-2 calibration, and DCC on-demand events.
- CR2 PMA and PCS override state for lane/supervisor handshakes, PWM clocks/data, termination, IQ phase maps, ATE controls, loopback, async signaling, vboost/iboost, VCO/ref calibration overrides, adaptation, LOS, RX valid, and TX data override.
- CR3 supervisor PLL state for MPLLA/MPLLB enables, dividers, multipliers, SSC, fractional update controls, HDMI clock divisions, charge-pump and gain settings, lock/power timers, calibration controls, DAC output, spread type, and output enables.
- CR3 analog support state for bandgap, prescaler, rtune, vref/pre-regulator, ATB/probe/power-measure, PLL VREG, lock, CP, PMIX, and miscellaneous MPLLAB settings.
- CR3 RTUNE state for RX/TX calibration enable, settle/result/eval/reset/ack counters, set values, stat values, and TX calibration codes.
- CR3 lane-0 TX/RX state for lane loopback, TX request/pstate/rate/width/MPLL selection, TX equalization cursors, async/beacon controls, clocks, reset, data enable, detect-RX request, lane master/repeater/clock sync controls, TX/RX ACK/valid/adaptation status, and TX pstate power enables.

Names containing `STAT`, `STATUS`, `ACK`, `OUT`, `ASIC_OUT`, `IDCODE`, `VER_ID`, `LOCK`, or `DONE` are likely status or mirror fields by convention. Names containing `OVRD`, `OVR`, `EN`, `REQ`, `CLR`, `MASK`, `CAL`, `RST`, `PWRUP_TIME`, or `PSTATE` are likely control/configuration fields. This header does not encode access permissions, reset values, timing rules, or write-one-to-clear semantics.

## Dependencies

- Direct include users of `dcn_4_1_0_sh_mask.h` in this tree include `dmub_dcn401.c`, `irq_service_dcn401.c`, `hw_translate_dcn401.c`, `hw_factory_dcn401.c`, `dcn401_clk_mgr.c`, and `dcn401_resource.c`.
- The constants depend on matching generated offset/register definitions for the same ASIC generation. The visible `DPCSSYS_*` register names also appear in generated DPCS offset/sh_mask headers for nearby generations, so consumers must use the DCN/DPCS header set selected by their register table rather than mixing generations.
- Register access depends on AMD display/amdgpu MMIO or indirect-register helpers outside this chunk.
- The source of truth is likely AMD's generated register database. This header is a generated C projection of that database, not the only semantic documentation for these fields.
- Neighboring chunks in this same source file provide the omitted start and continuation of register groups cut by the requested line range.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently write the wrong packed hardware field.
- Most fields are packed into 16-bit masks. Consumers should preserve reserved/not-connected fields during read-modify-write unless hardware docs explicitly permit clobbering them.
- Override fields are easy to misuse: setting an override value without its enable bit may do nothing, while setting the enable bit with a stale value can force a PHY signal into an unsafe state.
- Interrupt status and clear registers are split into similarly named `*_IRQ`, `*_IRQ_CLR`, `IRQ_MASK`, and `IRQ_MASK_2` groups. Confusing status, clear, and mask bits could lose events or leave interrupts stuck.
- MPLLA/MPLLB groups are highly repetitive. Copy/paste errors can target the wrong PLL while still compiling because corresponding A/B field names often have identical bit layouts.
- CR2/CR3 and lane/supervisor namespaces are mixed in one line range. Consumers must not treat `RAWLANEX`, `SUP`, and `LANE0` fields as interchangeable.
- The line range starts and ends mid-register-definition, so local completeness checks for matching shift/mask pairs will report false positives unless neighboring chunks are included.
- Generated spelling is part of the API. Odd names such as `SHIFT_MASTER_LANE_ORVD_EN`, `RTUNE_OVRD_EN`, `MPLLAB`, `MPLL_FRACN_EN` versus `MPLLA_FRACN_EN`, or `NC*` fields should not be normalized casually because macro users may depend on exact tokens.

## Unresolved Cross-Chunk References

- Lines before 124985 contain the comment for `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`; this chunk only includes its two shifts and two masks.
- The earlier CR2 raw-lane FSM fast-calibration sequence begins before this range with related `FAST_RX_CONT_*` registers, so the full calibration flow cannot be reconstructed from this chunk alone.
- Lines after 127385 complete `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1` with `TX_P1_ANA_DCC_COMP_CAL_EN`, reserved shift, all masks, and then continue into `P2` and TX power-up timing registers.
- Absolute register addresses, base indices, access methods, reset defaults, and read/write permissions are not present in this sh/mask slice. They require matching generated offset headers, register tables, driver code, or hardware documentation.
- Equivalent fields for other CR instances and other lanes are outside this chunk. This range cannot establish whether CR3 lane-0 settings are cloned, remapped, or uniquely wired relative to other lanes.


### chunk_351cf64a43ec_0053 lines 127386-129786

# Chunk Research: chunk_351cf64a43ec_0053

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 127386-129786

## Scope

This chunk is a slice of the generated AMD DCN 4.1.0 ASIC register shift/mask header. It exports C preprocessor constants for the `DPCSSYS_CR3` DPCS/PHY indirect register namespace, mostly lane 0 TX/stat/analog fields followed by lane 1 ASIC, TX, RX, adaptation, statistic, MPHY, and analog fields.

The chunk contains 2,171 `#define` lines: 1,083 definitions ending in `__SHIFT` and 1,088 definitions ending in `_MASK`. The mismatch is from chunk boundaries: the range starts inside `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1` after several earlier shift definitions, and ends inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1` before the remaining shifts and masks.

There are no functions, types, structs, enums, inline helpers, or executable statements. All visible API is register bitfield metadata.

## APIs And Exports

The public surface is macro-only. Consumers use names of the form:

- `REGISTER__FIELD__SHIFT`: the least-significant bit position of a hardware field.
- `REGISTER__FIELD_MASK`: the already-positioned bit mask for that field.

The visible macro groups include:

- Tail of lane 0 TX power control: `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`, complete `TX_PSTATE_P2`, TX power-up timers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- Lane 0 RX statistic collection: load values, data masks, pattern match controls, statistic source/control selectors, sample count, statistic counters 0-6, calibration compare clock control, additional match controls, and statistic stop.
- Lane 0 digital analog TX controls: TX override outputs, termination override, termination clock override, TX equalization override outputs, analog status, TX DCC DAC override outputs, and TX override output 2.
- Lane 0 analog TX register controls: TX override measurement, power override, alternate bus, analog test buses, DCC DAC, DCC control, termination code/control, override clock, misc controls, selector mux, voltage regulator control, and reserved registers.
- Lane 1 ASIC-facing override and status blocks: lane override inputs, TX override inputs 0-5, TX override outputs, RX override inputs 0-6, RX EQ override inputs, lane ASIC input, TX ASIC input/output, RX ASIC input/output, RX CDR/VCO ASIC input, and OCLA control.
- Lane 1 TX power and TX diagnostics: TX power states P0/P0S/P1/P2, TX power-up timers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- Lane 1 RX power, calibration, CDR, DPLL, and adaptation: RX power states P0/P0S/P1/P2, RX power-up timers, VCO calibration controls/timers/status, XAUI comma mask, RX LBERT control/error, CDR controls/status, DPLL frequency/bounds, adaptation configuration 0-9, adaptation reset, ATT/VGA/CTLE/DFE status, DFE DAC offsets, slicer controls, error slicer level, DAC selector controls, and adaptation CR bank address/data.
- Lane 1 RX statistic collection: load values, data masks, pattern match controls, statistic controls, sample count, counters 0-6, calibration compare clock control, additional match controls, and stop.
- Lane 1 MPHY and analog controls: MPHY RX PWM, termination low-speed, PWM clock stable count, TX analog override/equalization/termination controls, RX analog control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/update/termination/status fields, and the start of signal-detect override output 1.

Representative fields show the intended hardware surfaces: power-state enables, analog clock/reset/data enable sequencing, RX detect allowance, VBOOST allowance, DCC calibration, BERT pattern/error controls, RX CDR and DPLL tuning, adaptation timing and reset, CTLE/VGA/DFE status, analog override value/enable pairs, termination codes, slicer offsets, IQ phase adjustment, MPHY PWM controls, signal detect thresholds, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated register order:

1. It resumes lane 0 TX power-state field definitions from a previous chunk.
2. It completes lane 0 TX power/DCC/clock/LBERT groups.
3. It enumerates lane 0 RX statistic and lane 0 TX analog control groups.
4. It switches to lane 1 at `DPCSSYS_CR3_LANE1_DIG_ASIC_LANE_OVRD_IN`.
5. It lays out lane 1 ASIC override/mirror groups, lane 1 TX power/DCC/LBERT groups, lane 1 RX power/VCO/CDR/DPLL/adaptation/statistic groups, and lane 1 MPHY/analog groups.
6. It stops after the first four shift fields of `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`.

Actual behavior is supplied by external AMDGPU/DC display register access code that combines these constants with register addresses and read/modify/write helpers. This header slice does not validate field values, branch on hardware state, or initiate register I/O.

## State

The state represented here is hardware register state, not C memory owned by the header. Major state categories visible in this range include:

- TX power sequencing state: P-state controls for reference generator, VCM hold, analog/digital clocks, word clock, reset, serial enable, data enable, RX detection allowance, VBOOST allowance, and DCC compensation calibration.
- Timing and calibration state: TX/RX power-up timers, VCO calibration controls and status, DPLL frequency and bounds, DCC DAC settings, analog calibration DAC controls, and self-clear disable bits for update clocks.
- RX recovery and adaptation state: CDR control/status, adaptation configuration timers, adaptation reset, ATT/VGA/CTLE/DFE status, DFE tap status, slicer levels, DAC selector controls, and CR-bank address/data windows.
- Statistic and diagnostic state: RX statistic match patterns, masks, source selectors, sample counters, statistic counters, stop controls, LBERT pattern controls and error state, OCLA, analog status, and MPHY stable-count fields.
- Override state: ASIC TX/RX override inputs, analog TX/RX override outputs, termination override, equalization override, VCO override, signal-detect override, MPHY override, power override, update-enable controls, and paired `*_OVRD_EN` fields.
- Analog front-end state: TX DCC, TX termination, TX equalization, ATB routing, voltage regulation, RX AFE gain/CTLE, RX scope, RX slicer, IQ phase/sense, RX termination, and signal-detect threshold/calibration fields.

Most masks in this chunk are 16-bit register masks with an `L` suffix. Full-register data windows use `0xFFFFL`; single-bit controls use one-hot masks; multi-bit fields use contiguous masks such as `0x03FFL`, `0x1FE0L`, or `0xFC00L`.

## Dependencies

This chunk depends on the broader generated-header contract:

- Include guards, licensing, and any earlier address-block context are outside this line range.
- The companion DCN 4.1.0 offset header exposes the indirect access registers `regDPCSSYS_CR3_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR3_DPCSSYS_CR_DATA`, while similarly named DPCS 4.2.x offset headers contain `ixDPCSSYS_CR3_*` indirect register indices matching many names in this chunk. This suggests consumers must use the correct CR3 indirect address/data path or generated register tables outside this chunk.
- Downstream DCN 4.0.1 display code includes this header from files such as `dmub_dcn401.c`, `hw_translate_dcn401.c`, `hw_factory_dcn401.c`, `irq_service_dcn401.c`, `dcn401_clk_mgr.c`, and `dcn401_resource.c`.
- Runtime register helpers in AMD display code generally expect exact generated spelling for `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants. These constants are not useful without matching register address/index definitions and the driver-side access macros.
- Lane 0 and lane 1 definitions are structurally similar but not interchangeable: the lane prefix is part of the hardware register identity, not just documentation.

## Risks

- Boundary truncation risk: the chunk begins at line 127386, inside `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`. Earlier shifts for `TX_P1_ANA_REFGEN_EN` through `TX_P1_ALLOW_RXDET` are outside this chunk and are required for the complete register block.
- Boundary truncation risk: the chunk ends at line 129786, inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`. The later shifts and all masks for that register continue in the next chunk.
- Generated-header drift risk: manual edits to a shift or mask can silently corrupt hardware programming. This file should remain synchronized with the hardware register database and companion offset/index headers.
- Reserved-field risk: many `RESERVED_*` masks are exposed. Driver code should preserve or ignore reserved bits according to the hardware programming sequence, not treat them as ordinary feature controls.
- Override-pair risk: many controls have value and enable fields. Enabling an override with stale value bits, or setting value bits without the enable bit, can produce subtle PHY behavior differences.
- Lane-copy risk: lane 0 and lane 1 names differ only by prefix for many blocks. Using a lane 0 mask with a lane 1 index, or mixing TX and RX analog groups, can compile but address the wrong hardware field.
- Hardware side-effect risk: reset, power, clock enable, calibration trigger, DCC, RX detect, VCO, CDR, DPLL, termination, and signal-detect fields can affect live display link training or PHY stability if written out of sequence.
- Width risk: masks are emitted as `L` constants. Consumers should use unsigned or sufficiently wide integer operations when composing fields, especially where high bits such as `0x8000L` or reserved masks are involved.

## Unresolved Cross-Chunk References

- Previous chunk: required for the start of `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`, including its comment and the first nine shift definitions before line 127386.
- Previous chunk: likely contains complete lane 0 TX P-state P0/P0S/P1 context needed to compare P-state layouts across all lane 0 TX power states.
- Next chunk: required to complete `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`, including `RX_ANA_SIGDET_CAL_EN`, `RX_ANA_SIGDET_CAL_EN_OVRD_EN`, `RESERVED_15_13`, and the corresponding masks.
- Next chunk: likely continues lane 1 analog RX signal-detect and TX DCC DAC override blocks, which are needed to finish the lane 1 analog register family visible at the end of this range.
- Companion generated headers: exact CR3 indirect indices and any generated register-list macros are outside this chunk. The nearby DCN offset header only shows the CR3 address/data access registers, while DPCS 4.2.x offset headers show many matching `ixDPCSSYS_CR3_*` indices.
- Runtime users: this macro-only slice does not reveal which DCN 4.1 link-training, PHY bring-up, diagnostics, or firmware-facing paths program these fields. Those call paths must be resolved from the DCN 4.0.1 display code and generated register tables.


### chunk_36f85ec5fff9_0054 lines 129787-132176

# Chunk Research: chunk_36f85ec5fff9_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 129787-132176

## Scope

This chunk is a generated-style AMD DCN 4.1.0 register field mask header slice. It contains only C preprocessor constants for DPCSSYS CR3 lane PHY/register fields: each hardware field is represented by a `__SHIFT` value and a `_MASK` value. There are no functions, structs, enums, variables, branches, loops, or direct MMIO operations in this range.

The slice spans 2,390 source lines and contains 2,182 `#define` lines: 1,091 `__SHIFT` definitions and 1,091 `_MASK` definitions across 209 visible register blocks. It starts inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1` and then covers the rest of lane1 analog TX/RX field definitions, most of lane2 digital ASIC/TX/RX power, calibration, adaptation, statistics, and analog override/status field definitions. It ends inside `DPCSSYS_CR3_LANE2_ANA_TX_ATB1`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU DCN code and generated register helpers:

- `DPCSSYS_CR3_LANE<n>_<block>_<register>__<field>__SHIFT` gives the low bit position of a field.
- `DPCSSYS_CR3_LANE<n>_<block>_<register>__<field>_MASK` gives the raw bit mask for that field.
- `//DPCSSYS_CR3_...` comments group the following field constants by register, but do not emit symbols.

Visible lane1 register groups include:

- The tail of signal-detect override output `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`, plus `SIGDET_OVRD_OUT_2`.
- Lane1 digital-to-analog TX override outputs for DCC DAC and TX miscellaneous override control: `DIG_ANA_TX_DCC_DAC_OVRD_OUT`, `DIG_ANA_TX_DCC_DAC_OVRD_OUT_2`, and `DIG_ANA_TX_OVRD_OUT_2`.
- Lane1 analog TX blocks for measurement override, power override, alternate bus, ATB selection, DCC DAC/control, termination code/control, override clock, miscellaneous TX controls, mux selection, voltage regulation, and reserved registers.
- Lane1 analog RX blocks for clocking, CDR/deserializer, SLC, power control, signal detect/squelch, calibration, ATB/regref measurement, VDAC range, CDR voltage regulation, and RX voltage regulation.

Visible lane2 register groups include:

- Digital ASIC lane override/input/output blocks: `DIG_ASIC_LANE_OVRD_IN`, `DIG_ASIC_TX_OVRD_IN_0` through `_5`, `DIG_ASIC_TX_OVRD_OUT` and `_OUT_1`, `DIG_ASIC_RX_OVRD_IN_0` through `_6`, RX EQ override inputs, lane ASIC inputs, TX/RX ASIC inputs/outputs, RX CDR VCO ASIC inputs, and OCLA.
- TX power and timing blocks: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `_5`, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT control.
- RX power, VCO calibration, CDR/DPLL, adaptation, and status blocks: `DIG_RX_PWRCTL_RX_PSTATE_*`, RX power-up timings, `DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_*`, VCO calibration timing/status registers, RX alignment mask, RX LBERT control/error, `DIG_RX_CDR_CDR_CTL_*`, `DIG_RX_CDR_STAT`, DPLL frequency/bounds, `DIG_RX_ADPTCTL_ADPT_CFG_*`, adaptation reset/status/DAC select registers, and `DIG_RX_STAT_*` match/stat/sample/count controls.
- MPHY and analog bridge blocks: MPHY RX PWM/termination/stable-count controls, `DIG_ANA_TX_*` override/equalization/termination outputs, `DIG_ANA_RX_*` control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/signal-change/phase-adjust outputs, `DIG_ANA_STATUS_*`, RX termination/signal-detect/MPHY override outputs, and the beginning of lane2 analog TX ATB definitions.

The macros are plain C preprocessor definitions with no type safety. Their correctness depends on consumers using a matching lane, register address, field mask, and field shift.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time substitution when a translation unit includes this header and passes these constants to register access helpers.

The repeated generated layout is:

1. A register comment marker names the hardware register.
2. Field `__SHIFT` constants appear in bit-position order.
3. Corresponding `_MASK` constants appear in the same field order.

Driver-side control flow is outside this chunk. In practice, downstream code will use these constants in read/modify/write sequences, polling loops, link-training procedures, calibration setup, or debug paths. This header does not define those sequences; it only provides the field encodings they rely on.

## State And Data Semantics

This chunk defines no in-memory state. The represented state is hardware state in DPCSSYS CR3 lane 1 and lane 2 PHY registers.

Important state domains visible in the field names include:

- TX analog control: DCC calibration ranges and controls, termination code programming, TX power override, loopback, reference generator and clock/data enable bits, fast-start, clock loopback, ACJTAG, alternate bus routing, ATB measurement muxes, voltage regulation, and reserved analog fields.
- RX analog control: RX clock selection/delay, CDR/deserializer parameters, squelch/signal-detect thresholds, RX power/control bits, calibration codes, ATB measurement points, VDAC ranges, CDR VREG, and RX VREG control.
- Lane2 ASIC override and observation state: TX/RX reset, data enable, request, rate/width, low-power detect, electrical/PCS control, equalization/DFE-related fields, VCO controls, status outputs, and OCLA/debug selection.
- Lane2 power state recipes: P0, P0S, P1, and P2 register fields for TX/RX analog enable/reset/standby/termination/DFE-related behavior, plus power-up timing registers that represent hardware sequencing delays.
- Lane2 calibration and recovery state: VCO calibration control/time/status, CDR control/status, DPLL frequency and frequency bounds, RX adaptation configuration, attenuation/VGA/CTLE/DFE status, DAC selections, slicer levels, and statistical counters/match controls.
- MPHY and analog bridge state: PWM control, RX termination low-speed control, analog TX/RX override outputs, AFE/CTLE/scope/slicer controls, IQ phase/sense controls, analog signal-change enable bits, termination code override outputs, and status reporting.

Many fields follow an override/value convention. For example, a value field is paired with an `_OVRD_EN`, `OVRD_`, or similarly named enable bit that controls whether hardware uses the software-provided value. This chunk does not document reset defaults or legal sequencing for those override enables.

Reserved fields are explicitly defined as masks and shifts, often covering high bits such as `RESERVED_15_8`, `RESERVED_15_13`, or similar ranges. Consumers should generally preserve reserved bits unless hardware documentation or generated register programming rules say otherwise.

## Dependencies

The only direct language dependency is the C preprocessor. The constants become meaningful when combined with:

- Matching DPCSSYS CR3 register address definitions from neighboring generated AMD DCN 4.1.0 ASIC register headers.
- AMDGPU register access helpers that combine field values, masks, and shifts for MMIO read/modify/write operations.
- DCN link/PHY, DisplayPort, power-management, calibration, debug, or bring-up code that knows when these fields should be programmed.

The chunk depends on strict naming consistency. A caller must pair `DPCSSYS_CR3_LANE2_*` masks with lane2 register addresses, and `LANE1` masks with lane1 register addresses. Some duplicated lane fields may have identical bit layouts, but this file does not guarantee that all duplicated blocks are interchangeable.

## Risks

- The range starts at line 129787 inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`; the register comment and earlier fields for `RX_ANA_SIGDET_HF_THRESH`, `RX_ANA_SIGDET_HF_THRESH_OVRD_EN`, `RX_ANA_SIGDET_HF_CAL_TUNE`, and `RX_ANA_SIGDET_CAL_TUNE_OVRD_EN` are outside this chunk.
- The range ends at line 132176 inside `DPCSSYS_CR3_LANE2_ANA_TX_ATB1`; remaining masks for `MEAS_ATB_CAL_IREF`, `MEAS_ATB_VREG`, `MEAS_ATB_VPH_HALF`, and `RESERVED_15_8`, plus the next `ANA_TX_ATB2` register, continue after this chunk.
- Mask/shift definitions are untyped macros. A wrong lane, wrong register, or wrong field pairing can compile cleanly while programming the wrong hardware bits.
- Reserved fields are exposed as named masks. Accidentally writing them may affect undocumented analog PHY behavior.
- Override-enable fields are high risk because value and enable bits must be coordinated. Setting a value without enabling the override may do nothing; enabling an override with a stale value may disrupt hardware-managed link, calibration, or power sequencing.
- TX/RX power-state and power-up timing macros are particularly sensitive. Incorrect use can cause link training failures, CDR instability, signal-detect errors, calibration failures, or bad low-power state transitions.
- Status and counter fields are adjacent to control fields in the macro namespace. Callers need to know from the address/register definitions and hardware guide whether a field is read-only, write-one-to-clear, self-clearing, or writable control.

## Unresolved Cross-Chunk References

- Previous chunk: full context for `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1` starts before line 129787.
- Next chunk: `DPCSSYS_CR3_LANE2_ANA_TX_ATB1` continues after line 132176, followed by `DPCSSYS_CR3_LANE2_ANA_TX_ATB2` and later lane2 analog TX/RX definitions.
- Register address macros are outside this slice, so this report cannot map these masks/shifts to MMIO offsets.
- Runtime users are outside this chunk. Sequencing for power states, calibration, adaptation, signal detect, DCC, CDR/DPLL, and override programming must be resolved in driver code and hardware documentation.
- Reset values, access modes, and side effects are not represented in this header slice. They must be inferred from generated register metadata, other headers, or hardware programming guides.


### chunk_3d2b0033bce5_0055 lines 132177-134582

# Chunk Research: chunk_3d2b0033bce5_0055

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 132177-134582

## Scope

This chunk is a slice of the generated DCN 4.1.0 shift/mask register header. It defines C preprocessor constants for bit positions and bit masks in `DPCSSYS_CR3_*` registers. The range is data-only: there are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The chunk begins inside the `DPCSSYS_CR3_LANE2_ANA_TX_ATB1` register definition, containing only its trailing mask macros. It then covers the remainder of lane 2 analog TX/RX bitfields, a large lane 3 digital/analog register block, common raw CR3 controls, raw lane 0 PCS transfer and FSM controls, and the first raw lane 0 IRQ status bits through `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_RATE_IRQ`. The next IRQ fields continue outside this requested range.

## APIs And Data Defined

The visible API is a generated set of `#define` constants with names shaped as:

- `DPCSSYS_CR3_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR3_<block>_<register>__<field>_MASK`

Consumers use the `__SHIFT` constants to position field values and the `_MASK` constants to isolate or update bit ranges in the corresponding MMIO register. Most visible registers are 16-bit field layouts: low bits define active control/status fields and high bits are frequently `RESERVED_*`, `NC*`, or full-width payload fields such as `0xFFFFL`.

Major visible register families are:

- `DPCSSYS_CR3_LANE2_ANA_TX_*`: analog TX measurement, DCC DAC, termination-code, clock override, miscellaneous drive controls, mux selection, voltage-regulator, and reserved fields.
- `DPCSSYS_CR3_LANE2_ANA_RX_*`: analog RX clock/CDR, slicer, power, signal detect, calibration, ATB measurement, VDAC range, and RX regulator controls.
- `DPCSSYS_CR3_LANE3_DIG_ASIC_*`: lane/ASIC override and observed input/output signals for TX and RX controls.
- `DPCSSYS_CR3_LANE3_DIG_TX_PWRCTL_*`: TX power-state fields for `P0`, `P0S`, `P1`, and `P2`, TX power-up timing fields, and DCC DAC request/ack/address/bank controls.
- `DPCSSYS_CR3_LANE3_DIG_RX_STAT_*`: RX statistic loader, data mask, pattern-match controls, statistic source/shift controls, counters, stop control, and compensation clock control.
- `DPCSSYS_CR3_LANE3_DIG_ANA_*` and `DPCSSYS_CR3_LANE3_ANA_TX_*`: digital-to-analog TX override outputs, TX equalization override outputs, status, DCC DAC override output fields, analog TX measurement, power override, ATB, DCC, term-code, clock, mux, regulator, and reserved fields.
- `DPCSSYS_CR3_RAWCMN_DIG_*`: common raw CR3 controls for MPLLA/MPLLB overrides, SSC, lane FSM operation extension, MPLL state, TX calibration code, SRAM init status, OCLA, support analog overrides, firmware/PCS ID codes, always-on RTUNE values, power-gating, support override, VREF status, reset handshakes, and miscellaneous common config.
- `DPCSSYS_CR3_RAWLANE0_DIG_PCS_XF_*`: raw lane 0 PCS TX/RX override inputs, PCS input/output fields, RX adaptation acknowledge/FOM, directed TX pre/main/post controls, lane number, ATE override fields, RX equalization overrides, termination controls, and phase-2 calibration.
- `DPCSSYS_CR3_RAWLANE0_DIG_FSM_*`: raw lane 0 FSM override/status monitoring, fast RX/TX calibration/adaptation bits, common calibration status, fast flag aggregation, CR lock, TX DCC flags/status, OCLA, TX equalization update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_*`: first raw lane 0 IRQ request/status definitions for reset return request, RX reset, RX request, and RX rate IRQ.

The chunk contains 234 register-comment markers and over two thousand `#define` lines. The exact macro count is skewed by chunk boundaries and by fields whose names contain mask-like words, but the practical pattern is paired shift/mask definitions for each named field.

## Control Flow

There is no direct runtime control flow in this chunk. Its constants affect control flow indirectly through display-driver MMIO helpers that include this header and use token-pasted register/field names to build read-modify-write operations.

The typical consuming flow is:

1. A DCN 4.1.0 source file includes this generated `*_sh_mask.h` header together with the matching offset/header definitions.
2. Driver register tables or helper macros select a register name and field name.
3. The helper uses the field's `_MASK` and `__SHIFT` constants to clear, set, encode, or decode that bitfield.
4. The resulting value is written to or read from DPCSSYS CR3 MMIO registers controlling PHY lane, analog, PCS, FSM, calibration, power, status, or IRQ behavior.

Because the data is compile-time only, there are no local error paths. A bad macro value would instead alter later hardware programming by targeting the wrong bits.

## State And Data Effects

This chunk has no mutable C state. Its state effects are entirely on hardware state through consumers.

The bitfields describe controls and status for:

- Lane 2 analog TX/RX measurement and calibration state, including ATB selection, DCC DAC control, term-code updates, clock and word-clock enables, RX CDR/VCO/regulator settings, signal-detect, power controls, VDAC ranges, and calibration done/override fields.
- Lane 3 TX/RX override state crossing between ASIC-facing digital controls and analog-facing PHY controls.
- Lane 3 TX power-state sequencing and DCC DAC handshakes, including request, update, setup/hold/pulse extension, acknowledge, address, and bank fields.
- RX statistic and pattern-match state used for diagnostics, correlation/statistic collection, counter snapshots, masks, source selection, and stop/start controls.
- Common CR3 PLL, SSC, power-gating, reset, support, SRAM, firmware-ID, RTUNE, and VREF state.
- Raw lane 0 PCS transfer controls and FSM calibration/adaptation status for startup, continuous calibration/adaptation, DCC, VCO, IQ, AFE, DFE, receiver power-up, TX common-mode, TX RX-detect, and lock/state-monitoring flows.
- Raw lane 0 IRQ status/request bits for reset and RX events.

Many registers use explicit override-enable and override-value pairs. Those fields are a key invariant for consumers: setting a value bit without its corresponding override-enable bit usually should not force hardware behavior.

## Dependencies

- This header depends on the matching DCN 4.1.0 offset/address definitions for the actual register addresses. This chunk defines only field masks and shifts.
- It is part of the AMDGPU DRM display register-map layer under `drivers/gpu/drm/amd/include/asic_reg/dcn`; generated DCN display code and PHY/link programming code consume these macros through register-table and bitfield helper macros.
- Consumers likely include display-core PHY, link encoder, AUX/DP, power, calibration, or diagnostic code that references `DPCSSYS_CR3_*` names. The chunk itself does not show those call sites.
- Naming consistency with adjacent generated ASIC headers is a dependency. Token-pasting access macros require exact register and field spellings such as `DPCSSYS_CR3_RAWLANE0_DIG_FSM_FAST_FLAGS__RX_FAST_VREF_CAL_MASK`.
- The hardware specification or generator database is an external dependency for the numeric truth of each shift and mask. The source file does not explain field semantics beyond macro names.

## Risks And Invariants

- The highest-risk invariant is numeric fidelity. Changing a shift or mask can silently program the wrong hardware bits while still compiling.
- Register and field names are part of the driver API. Renaming or reordering suffixes can break token-pasting users even when numeric values are unchanged.
- Reserved and `NC*` masks must be preserved. Consumers performing read-modify-write operations rely on masks not crossing into reserved bits unless the hardware contract explicitly permits it.
- Override-enable/value pairs must remain paired and correctly positioned. This chunk has many `*_OVRD_*`, `OVERRIDE_*`, `*_OVRD_EN`, and `*_OVRD_VAL` fields across lane 2, lane 3, common, PCS, and FSM blocks.
- Lane prefixes are semantically important. This chunk mixes `LANE2`, `LANE3`, `RAWCMN`, and `RAWLANE0`; copy/paste errors between similarly named lane blocks would compile but target the wrong PHY lane or common register block.
- Several fields are full-width payload or counter fields (`0xFFFFL`, `0x7FFFL`, etc.), while many others are single-bit flags. Update helpers must encode values with the matching mask width, not assume all fields are booleans.
- The chunk is not standalone. It starts after the `DPCSSYS_CR3_LANE2_ANA_TX_ATB1` shift definitions and ends before the remaining raw lane 0 IRQ definitions.

## Unresolved Cross-Chunk References

- Lines before 132177 contain the start of `DPCSSYS_CR3_LANE2_ANA_TX_ATB1`, including its register comment and shift definitions for the masks visible at this chunk's first lines.
- Lines after 134582 continue the raw lane 0 IRQ-control block, starting with `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_PSTATE_IRQ` and later IRQ clear/status definitions.
- The matching DCN 4.1.0 register offset header is required to map these field masks to concrete MMIO addresses.
- The driver code that interprets lane 2/lane 3/raw-lane/common CR3 fields is outside this chunk, so read/write ordering, locking, polling, and hardware sequencing cannot be verified here.
- The generator input or hardware register specification is not present in this chunk; reasons for reserved gaps, field widths, and lane/raw-lane naming boundaries remain external.


### chunk_777145be6bf1_0056 lines 134583-137008

# Chunk Research: chunk_777145be6bf1_0056

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 134583-137008

## Scope

This chunk is a generated AMD DCN 4.1.0 ASIC register bitfield header slice. It defines C preprocessor constants for register field shifts and masks under the `DPCSSYS_CR3_RAWLANE*` namespace. There are no functions, structs, enums, executable statements, or direct MMIO operations in this range; the public surface is entirely `#define` symbols used by other display-driver register access helpers.

The range starts in the middle of the RAWLANE0 register set at `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_PSTATE_IRQ` and ends in the first fields of `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN`. It therefore contains partial lane blocks at both boundaries and one complete lane-shaped block for RAWLANE1.

## APIs And Exports

The exported API is a set of macro pairs following the pattern:

- `DPCSSYS_CR3_RAWLANE<N>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR3_RAWLANE<N>_<BLOCK>_<REGISTER>__<FIELD>_MASK`

Visible register groups include:

- RAWLANE0 tail: interrupt control, PMA transfer override/input/output registers, TX/RX control status, PCS ATE override and PCS transfer registers.
- RAWLANE1: PCS transfer and ATE override registers, lane number/reserved fields, RX equalization and termination controls, FSM override/status/fast-state flags, IRQ status/clear/mask registers, PMA transfer controls, TX/RX control status, and PCS ATE/override registers.
- RAWLANE2 beginning/middle: PCS transfer and ATE override registers, RX equalization and termination controls, FSM status/fast-state flags, IRQ status/clear/mask registers, PMA transfer controls, and the beginning of MPHY override input fields.

Most single-bit status/control registers define a functional bit at shift `0x0` with mask `0x0001L`, followed by a reserved mask such as `0xFFFEL`. Wider 16-bit control/status registers define consecutive fields with masks from `0x0001L` through high bits, commonly reserving unused upper ranges.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow lives in consumers that combine these constants with register read/modify/write helpers, for example:

- compute a field value by shifting by the `__SHIFT` macro;
- isolate or update a field using the corresponding `_MASK`;
- preserve reserved bits by masking only named fields;
- enable, clear, or query interrupt bits through lane-specific IRQ registers.

The macro organization mirrors hardware register layout rather than software execution order. Repeated RAWLANE blocks suggest that higher-level driver logic can apply the same programming sequence to multiple physical lanes by selecting the lane-specific register address definitions from neighboring parts of the header and using these matching mask definitions.

## State Model

The state represented here is hardware register state, not C object state. Important visible categories are:

- IRQ state: RX reset/request/rate/pstate/adaptation, phase-2 calibration request/disable, lane transceiver mode, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request status/clear/mask fields.
- PMA transfer/override state: MPLLA/MPLLB lane and supervisor states, TX/RX request/reset overrides, TX beacon and async controls, TX/RX PMA data enable overrides, PMA acknowledge bits, lane retune request/ack, and MPHY PWM fields.
- PCS transfer/override state: ATE TX/RX override fields, PCS TX/RX input and output handshake/status fields, adaptation acknowledge/FOM, TX pre/main/post direction fields, lane number, equalization override, termination control, and phase-2 calibration fields.
- FSM state: override controls, memory address/status monitors, fast-state indicators for RX startup/adapt/calibration/power/VCO paths, common calibration status, continuous adaptation/calibration flags, CR lock, TX DCC flags/status, OCLA fields, TX EQ update flag, RCAL status, and RX IQ phase offset.

Many fields are write-enable/value pairs, such as `*_OVRD_VAL` plus `*_OVRD_EN`. Consumers must treat these pairs as coupled state: setting an override value without the corresponding enable bit generally has no effect, while enabling an override with an unintended value can force hardware behavior.

## Dependencies

This chunk depends on the rest of the same generated ASIC header family for:

- register address macros corresponding to these shift/mask names;
- adjacent shift/mask definitions before line 134583 and after line 137008;
- naming consistency across RAWLANE0/1/2 and likely other lanes;
- common AMD display register helper macros that consume `__SHIFT` and `_MASK` constants.

It has no direct include dependency in the visible lines. Its practical dependency is textual inclusion by AMDGPU DCN code that uses these symbols during compilation. A missing or renamed macro in this header would surface as compile-time failures in consumers; an incorrect numeric mask or shift would compile but can corrupt hardware register programming.

## Risks

- Boundary incompleteness: the chunk begins after the start of RAWLANE0 and ends mid-register for RAWLANE2 `DIG_PMA_XF_MPHY_OVRD_IN`; complete semantics require neighboring chunks.
- Copy-generation drift: RAWLANE1 and RAWLANE2 mostly repeat lane-local definitions. A single shifted mask mismatch between lanes would be hard to detect by syntax alone and could affect only one physical lane.
- Reserved-bit handling: many registers expose `RESERVED_*` masks. Consumers should avoid writing reserved fields unless the surrounding hardware programming sequence explicitly requires preserving full register values.
- Interrupt clear semantics: `*_IRQ_CLR` fields are usually write-sensitive hardware bits. Using generic read/modify/write patterns without knowing write-one-to-clear or write-zero-to-clear behavior can drop or retrigger interrupts.
- Override enable/value coupling: fields named `*_OVRD_EN` and `*_OVRD_VAL` can force PMA/PCS/TX/RX behavior. Incorrect masks here could disable normal hardware negotiation, calibration, loopback, or data enable sequencing.
- Numeric literal width: masks use `L` suffix and 16-bit-looking values. Consumers should avoid assuming 32-bit field widths from the C type alone; the effective hardware fields in this slice are mostly 16-bit.

## Unresolved Cross-Chunk References

- The register address definitions for these mask names are not visible in this chunk and should be resolved elsewhere in `dcn_4_1_0` ASIC register headers.
- RAWLANE0 definitions before `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_PSTATE_IRQ` are outside this range; earlier RAWLANE0 PCS/FSM/IRQ fields may establish the full repeated lane template.
- RAWLANE2 `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN` continues after line 137008, so its full field list and masks are incomplete here.
- RAWLANE3 or later lane definitions, if present, are outside this chunk and are needed to verify lane-to-lane symmetry across the complete file.
- Consumer code that maps these macros into actual register programming flows is not visible; behavioral meaning is inferred from macro names and common AMD register-mask conventions.


### chunk_c4ce2d909950_0057 lines 137009-139456

# Chunk Research: chunk_c4ce2d909950_0057

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 137009-139456

## Scope

This chunk is a generated-style AMD DCN 4.1.0 register field mask header slice for DPCSSYS CR3 raw lane and always-on lane registers. It contains preprocessor constants only: `__SHIFT` bit positions and `_MASK` values for 16-bit register fields. There are no functions, structs, branches, loops, storage definitions, or direct MMIO accesses in this range.

The requested range spans 2,448 source lines. It contains 2,128 `#define` lines and 320 register comment markers. The slice begins mid-register in `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN`, covers the rest of rawlane2 PMA/PCS/TX/RX control definitions visible here, then covers a large rawlane3 PCS/FSM/IRQ/PMA/TX/RX control block, followed by always-on analog lane definitions for `RAWAONLANE0`, `RAWAONLANE1`, and the start of `RAWAONLANE2`.

## APIs And Macro Surface

The exposed API is the AMDGPU generated register-field naming convention:

- `DPCSSYS_CR3_<lane/block/register>__<field>__SHIFT` gives the low bit position of a field.
- `DPCSSYS_CR3_<lane/block/register>__<field>_MASK` gives the raw mask for that field.
- `//DPCSSYS_CR3_<register>` comments group the following field constants by hardware register but do not define C symbols.

Major macro groups visible in this chunk:

- `RAWLANE2_DIG_PMA_XF_*`, `DIG_TX_CTL_*`, `DIG_RX_CTL_*`, and `DIG_PCS_XF_ATE_*` tail definitions for PWM/MPHY overrides, TX/RX FSM controls, LOS/data-enable timers, continuous calibration status, ATE override fields, MPLL loop controls, RX valid override, and TX override input 2.
- `RAWLANE3_DIG_PCS_XF_*` definitions for TX/RX override inputs, PCS inputs/outputs, lane number, reserved registers, ATE overrides, RX equalization/termination/phase calibration, RX adaptation ACK/FOM, and TX pre/main/post cursor direction fields.
- `RAWLANE3_DIG_FSM_*` definitions for FSM override/jump control, memory address/status monitoring, fast RX/TX calibration shortcut bits, common calibration status, continuous adaptation flags, register/memory locks, DCC flags/status, OCLA enable bits, TX EQ update status, RCAL/MPLL common calibration status, and RX IQ phase offset.
- `RAWLANE3_DIG_IRQ_CTL_*` definitions for RX/TX reset, request, rate, pstate, adaptation, lane mode, phase-2 calibration, loopback, and DCC on-demand interrupt status/clear registers plus aggregate IRQ mask registers.
- `RAWLANE3_DIG_PMA_XF_*`, `DIG_TX_CTL_*`, `DIG_RX_CTL_*`, and `DIG_PCS_XF_ATE_*` definitions for lane/MPLL override, supervisor state, TX/RX PMA handshakes, RTUNE, MPHY PWM/async overrides, TX/RX FSM timing/control, and ATE PCS overrides.
- `RAWAONLANE0_DIG_*` and `RAWAONLANE1_DIG_*` analog always-on lane definitions for AFE/CTLE IDAC offsets, RX adaptation values, DFE offset/reference values, phase adjust, MPLL coarse tuning, power-up done, fast flags, slicer controls, common calibration status, adaptation control words, MPLL disable, RX/TX disable overrides, LOS/sigdet controls, PMA status, RX PMA override outputs, signal-detect calibration codes, RX VREFGEN, calibration code registers, RX DCC calibration code banks, TX DCC bank address/data/control, firmware config words, lane transceiver mode, and TX/RX DCC bypass controls.
- `RAWAONLANE2_DIG_*` begins at the end with AFE ATT/CTLE offset, RX IQ adaptation, RX adaptation FOM, and the first `DFE_SUMMER_ODD_IDAC_OFST__DATA__SHIFT` constant.

## Control Flow

There is no runtime control flow in this chunk. The operational relationship is compile-time substitution: translation units include this header and pass these constants to generated register field helpers or read/modify/write code elsewhere in AMDGPU DCN.

Within the data itself, each register block follows a predictable layout:

1. A comment names the register.
2. Field `__SHIFT` constants are listed in increasing bit order.
3. Matching `_MASK` constants usually follow in the same field order.

The chunk contains many duplicated layouts across lanes. For example, rawlane3 repeats the same high-level TX/RX PCS, PMA, TX control, RX control, and ATE groups that are visible for rawlane2. Likewise, the always-on lane0 and lane1 groups are nearly parallel, with lane2 starting at the range boundary. Consumers must still pair lane-specific masks with the matching lane-specific address macros; the C preprocessor does not enforce that relationship.

## State And Data Semantics

This header slice defines no mutable C state. It describes hardware state encoded in 16-bit DPCSSYS CR3 registers.

Visible rawlane state domains include:

- PCS request/reset/ack handshakes, power state, low-power detect, width/rate selection, MPLL A/B selection and state, DETRX request/results, TX/RX data enable, async data/enable controls, and TX/RX serial or parallel loopback enables.
- RX adaptation controls and status: AFE/DFE enable, adaptation request/continuous/offcan controls, adaptation ACK/FOM, RX equalizer attenuation/VGA/CTLE/DFE values, IQ phase adjustment, reference/VCO load values, and RX valid override.
- PMA-side controls: lane MPLLA/MPLLB enable override, supervisor state, TX/RX reset/request overrides, TX beacon/async/clock/data enables, RX data enable, RTUNE request/ack, MPHY PWM clocks/data/term controls, and RX PMA IQ phase map override.
- TX/RX control timing: TX wait-for-MPLL-off time, RX-detect allowance by power state, TX clock selection, async beacon wait, RX LOS mask count, RX data-enable override counts, and continuous DCC/adaptation status.
- IRQ state: per-event status and clear bits for RX/TX reset/request/rate/pstate/adaptation events, lane mode, phase-2 calibration request/disable, lane loopback, and DCC on-demand events; aggregate mask registers control which events are masked.
- FSM and calibration state: override jump address/start/break bits, FSM monitor state and ALU/status flags, fast calibration bypass/shortcut flags, common calibration init/done bits, CR register/memory locks, TX DCC flags/status, and OCLA capture enables.

Visible always-on lane state domains include:

- Analog RX adaptation and calibration results: AFE/CTLE offsets, IQ/ATT/VGA/CTLE/DFE tap adaptation, DFE even/odd VDAC and reference offsets, RX phase adjustment, slicer control, RX adaptation done, and RX adaptation FOM.
- PLL and common calibration state: MPLLA/MPLLB coarse tune, MPLL disable bits, MPLL/RCAL init/done status, MPLL background state delay controls, and power-up done bits.
- Fast calibration flags: one-shot and continuous fast RX startup/adaptation/AFE/DFE/bypass/reference/IQ/VCO/DCC/VPHUD/VREF/sigdet flags plus TX common mode/RXDET/DCC flags.
- Signal-detect and PMA override state: LOS mask count, signal-detect filter controls, PMA SQ/VREF/termination/sigdet override values and enables, sigdet calibration enable/code fields, sigdet output override/input fields, RX VREFGEN enable, and TX/RX DCC bypass AC-cap override/input fields.
- Firmware/programming data registers: full-width `FW_MM_CONFIG`, `FW_CALIB_CONFIG`, `TX_DCC_CONFIG`, and `ADPT_CTL_0` through `ADPT_CTL_7` values.

Many fields follow the hardware override pattern of adjacent value and enable bits, such as `*_OVRD_VAL` plus `*_OVRD_EN`. The macros encode positions only; they do not define reset values, ordering requirements, or whether a field is read-only/write-only.

## Dependencies

Direct dependencies are limited to the C preprocessor and consumers that include this generated header. The constants are meaningful only with matching register address definitions from the same DCN 4.1.0 ASIC register set, likely neighboring `dcn_4_1_0_offset.h` or generated register headers in `drivers/gpu/drm/amd/include/asic_reg/dcn`.

Expected downstream consumers are AMDGPU DCN display/link/PHY code paths that program DPCSSYS/PHY registers through register access helpers. This chunk does not include those helpers, register base addresses, hardware reset values, or sequencing code.

The lane/block prefixes are part of the dependency contract. Applying `RAWLANE3` masks to rawlane2 addresses, or `RAWAONLANE1` masks to a lane0 register, may appear to work where duplicated bit layouts match, but that is not guaranteed by this chunk and can silently program the wrong hardware lane.

## Risks

- The range begins in the middle of `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN`; earlier shifts and the register comment are outside this chunk. A merged report should reconcile that partial register with the previous chunk.
- The range ends immediately after `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST__DATA__SHIFT`; the remaining reserved shift and masks for that register continue after this chunk.
- This generated macro surface is untyped. Mask/shift mismatches, duplicate definitions, stale generated values, or address/mask lane mismatches are not caught by C type checking.
- Reserved fields are explicitly named and masked throughout the chunk. Driver code should preserve or avoid reserved bits unless hardware documentation requires otherwise, especially for analog PHY and calibration registers.
- Override value/enable pairs are easy to misuse. Setting only a value bit may have no effect, while enabling overrides during normal PHY sequencing can bypass hardware-controlled link training, calibration, or low-power transitions.
- Many fields control analog calibration, DCC, signal detection, VCO, PLL, RX adaptation, and power state timing. Incorrect values can cause intermittent link training, CDR lock, signal-detect, DFE/CTLE adaptation, or power transition failures that are hard to reproduce.
- Several register groups repeat across rawlane and always-on lanes. Mechanical generation reduces manual error, but also means a generator bug can propagate consistently across multiple lanes.

## Unresolved Cross-Chunk References

- Previous chunk: the complete `DPCSSYS_CR3_RAWLANE2_DIG_PMA_XF_MPHY_OVRD_IN` register group starts before line 137009.
- Next chunk: `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST` is only started in this chunk; its remaining fields continue after line 139456.
- Address macros, register offsets, reset defaults, and field access helper macros are outside this slice.
- Runtime users and programming sequences for PCS/PMA/FSM/IRQ/always-on analog fields are outside this chunk, so behavioral ordering, polling, interrupt handling, and calibration policies must be resolved from other driver files or hardware documentation.


### chunk_dac8278d42f3_0058 lines 139457-141916

# Chunk Research: chunk_dac8278d42f3_0058

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 139457-141916

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header. It defines preprocessor constants for register field bit positions and masks; there are no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals in the requested range.

The range contains 2,133 `#define` lines across 328 visible register comment blocks: 1,070 `__SHIFT` constants and 1,063 `_MASK` constants. The slight mismatch is caused by chunk boundaries: the range starts after the first two shift macros for an already-open RAWAONLANE2 register and ends before the last masks of an already-open SUPX analog register.

## APIs And Data Defined

The exported API is the macro naming convention used by AMDGPU register access helpers:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT`: bit index for a register field.
- `DPCSSYS_CR3_*__<FIELD>_MASK`: field mask for the same field.

Major register families in this range:

- Tail of `DPCSSYS_CR3_RAWAONLANE2_DIG_*`: lane-2 raw always-on lane digital field definitions for DFE phase/reference offsets, RX phase adjustment, DFE data/bypass/error offsets, IQ phase adjustment, MPLLA/MPLLB coarse tune, power-up done, RX adaptation values, fast path flags, slicer controls, common calibration status, TX/RX override inputs and outputs, LOS/sigdet filtering, DCC calibration and bank controls, firmware config, lane transceiver mode, TX/RX DCC, and bypass AC capacitor input.
- Full `DPCSSYS_CR3_RAWAONLANE3_DIG_*` block: the same per-lane digital surface for lane 3, including AFE ATT/CTLE offsets and RX adaptation/FOM registers that begin before this chunk for lane 2.
- Full `DPCSSYS_CR3_RAWAONLANEX_DIG_*` block: a lane-X alias or broadcast-style digital surface with the same field layout pattern as lanes 2 and 3.
- `DPCSSYS_CR3_SUPX_DIG_*`: supervisor digital fields for ID codes, refclk overrides, MPLLA/MPLLB divider and HDMI clock overrides, MPLL override inputs, SSC peak/stepsize programming, charge-pump and gearshift overrides, supervisor override input/output, prescaler override, level override, ASIC input/status mirrors, bandgap status, PMA version ID, and MPLL CP/GS ASIC inputs.
- `DPCSSYS_CR3_SUPX_ANA_*`: supervisor analog fields for prescaler, RTUNE, bandgap, switch power measurement, pre-regulator/VREF generation, charge-pump pre-regulator, MPLLAB miscellaneous controls, MPLLAB override controls, analog test bus selection, VREG controls, output clock controls, lock controls, and the beginning of MPLLAB control register 2.

Most individual registers are 16-bit field maps. Common field patterns include low-bit data fields such as `DATA`, `*_ADPT_VAL`, `*_CODE`, `*_REG`, or `*_IN`, paired with high-bit `RESERVED_*`/`NC*` masks. More complex registers expose multiple single-bit controls and packed small fields, especially `FAST_FLAGS`, `FAST_FLAGS_2`, `RX_OVRD_OUT_*`, `SUPX_DIG_*_OVRD_IN_*`, `SUPX_DIG_*_ASIC_IN_*`, and `SUPX_ANA_MPLLAB_*`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish the lane-2 RAWAON digital block that began before the range.
2. Define the complete lane-3 RAWAON digital block.
3. Define the complete lane-X RAWAON digital block.
4. Define the SUPX digital supervisor block.
5. Define the SUPX analog supervisor block through part of `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2`.

Runtime sequencing, polling, and conditional programming decisions are performed by driver code that includes this header and combines these field macros with matching register offset macros.

## State And Data Effects

This header chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, take locks, or issue I/O.

The constants indirectly affect hardware state when consumer code uses them to compose register values. The affected hardware surfaces include:

- DisplayPort/PHY receive lane adaptation and calibration state for RAWAON lanes 2, 3, and lane-X selection.
- DFE, AFE, CTLE, VGA, IQ, slicer, reference-level, phase-adjustment, and signal-detect programming.
- MPLLA/MPLLB power-up, coarse tune, clock override, SSC, charge-pump, gearshift, reset, lock, and output clock controls.
- Supervisor-level refclk, prescaler, bandgap, RTUNE, VREF, analog test bus, and ASIC input/status mirror fields.
- Fast startup/adaptation/calibration controls whose bit positions determine whether firmware or driver code bypasses or accelerates PHY bring-up steps.

Because this is a shift/mask header, consumers depend on the invariant that every field mask matches the bit layout of the corresponding offset macro in the paired DCN 4.1.0 offset header.

## Dependencies

Visible and inferred dependencies:

- Paired register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` or an equivalent generated offset header for DCN 4.1.0.
- AMDGPU DCN display code includes generated ASIC register headers and uses these field macros through register helper macros that shift values and apply masks.
- The macro namespace is global after inclusion, so these names must remain unique for the selected ASIC family and synchronized with other generated DCN 4.1.0 headers.
- Hardware register database generation is an external dependency. The source tree shows the generated field layout, but not the silicon documentation or validation rules behind each bit.
- Correct use depends on consumer code knowing whether each field is writable control, read-only status, override enable, status mirror, reserved, or no-connect.

## Risks And Invariants

- Boundary risk: line 139457 starts with masks for `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST`; that register's comment and shift definitions are before this chunk.
- Boundary risk: line 141916 ends inside `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2`; several masks for that register continue after this chunk.
- Register fields are highly repetitive across RAWAONLANE2, RAWAONLANE3, and RAWAONLANEX. Copy/generation mistakes can be difficult to detect because the names differ mainly by lane number or lane-X alias while masks and shifts are often identical.
- Reserved and `NC` fields are explicitly named and masked. Driver code should preserve or avoid writing these bits unless hardware documentation requires a specific value.
- Several registers contain paired override-enable and override-value fields. Misaligned shifts or masks can invert control ownership between hardware/firmware and driver-written values.
- Status and control fields are interleaved in this range. Treating read-only status mirrors such as `*_ASIC_IN_*`, `*_OVRD_OUT`, calibration done/status, or ID-code fields as writable controls would be a consumer bug.
- Fast-flag and calibration fields influence PHY initialization and adaptation timing. Incorrect bit definitions can cause failed link bring-up, unstable signal detection, or incorrect RX/TX calibration behavior.
- SUPX analog fields include PLL, bandgap, VREG, charge-pump, and test-bus controls. Incorrect masks here may affect shared PHY resources rather than a single lane.

## Unresolved Cross-Chunk References

- The start of `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST`, including its comment and `DATA`/`RESERVED_15_8` shift macros, is before this chunk.
- Earlier RAWAONLANE2 fields such as AFE ATT/CTLE, RX adaptation IQ/FOM, and the beginning of DFE summer offset are before the requested range.
- The remaining masks for `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` are after this chunk, along with later SUPX analog registers and the file-level trailer.
- The matching offset definitions for all visible registers are outside this chunk and are required to connect these field layouts to MMIO addresses.
- Consumer-side sequencing, locking, polling timeouts, and firmware ownership rules are not visible in this macro-only range.


### chunk_9d7656e5d3f1_0059 lines 141917-144310

# Chunk Research: chunk_9d7656e5d3f1_0059

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 141917-144310

## Scope and Structure

This chunk is a generated AMD DCN 4.1.0 ASIC register shift/mask header fragment. It contains preprocessor constants only: `#define` symbols for bit shifts and bit masks, grouped by comment markers of the form `//DPCSSYS_CR3_...`. There are no C functions, structs, enums, inline helpers, runtime branches, or local storage definitions in the requested range.

The slice starts in the middle of the `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` group, after several earlier `MPLLA_*__SHIFT` definitions that are outside this chunk, and ends in the middle of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2`, before its reserved shift and all mask definitions. The visible range contains 2,173 `#define` entries.

## APIs and Exports

The exported surface is a large set of C preprocessor symbols used by AMD display driver register access code. The naming scheme is:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset of a register field.
- `<REGISTER>__<FIELD>_MASK` for the field mask already positioned in the register word.

All constants in this chunk use 16-bit-looking masks with an `L` suffix, matching the surrounding generated register headers. Consumers are expected to combine these with register addresses from companion offset/header files and with common AMDGPU/DCN register access helpers or field macros. This chunk itself does not expose callable APIs.

Major exported register groups visible here include:

- `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` through `CTR7` and `CTR_PMIX`: analog MPLL A/B control fields for PLL ring, calibration current, VREG, charge pump, PFD, latch, DAC, reset, level conversion, PMIX mode, DLL, and reserved regions.
- `DPCSSYS_CR3_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR3_SUPX_DIG_MPLLB_*`: digital MPLL power override/status/timer/calibration/spread-spectrum field constants for both MPLL A and MPLL B.
- `DPCSSYS_CR3_SUPX_DIG_CLK_RST_*`, `RTUNE_*`, and `DIG_ANA_*`: supervisor clock/reset timing, reference/bandgap power-up timing, resistor-tuning configuration/status/set values, MPLL analog override outputs, RTUNE analog override, analog status, bandgap override, and PMIX override fields.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: per-lane ASIC-facing TX/RX override input/output, ASIC input/output, RX EQ/CDR/VCO sideband, OCLA, and lane/master clock/shift control field constants.
- `DPCSSYS_CR3_LANEX_DIG_TX_*`: TX power-state and power-up timing fields, DCC DAC control/address/acknowledge fields, TX clock alignment, and TX LBERT controls.
- `DPCSSYS_CR3_LANEX_DIG_RX_*`: RX power-state and timing fields, VCO calibration controls/status/time fields, RX CDR/DPLL controls/status, RX adaptation controls/status, DAC selector fields, statistic matcher/counter controls, MPHY controls, and RX LBERT error/control fields.
- `DPCSSYS_CR3_LANEX_DIG_ANA_*`: analog TX/RX override fields for TX lane power/equalization/termination/DCC, RX control/power/VCO/calibration/AFE/CTLE/scope/slicer/IQ/termination/MPHY/signal-detect, plus analog status fields.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is declarative and positional:

1. A comment names one hardware register.
2. One or more `__SHIFT` constants define each field's low bit.
3. Corresponding `_MASK` constants define the occupied bits.
4. The next comment starts the next register group.

For consumers, the runtime control flow happens elsewhere when code reads or writes hardware registers and applies these masks/shifts. This header only supplies the numeric constants that those operations depend on.

## State and Data Model

This chunk models hardware register layout state, not software-owned state. The constants define:

- MPLL A/B state fields: enable, reset, lock, calibration, DAC, power, timers, spread type, divider/clock controls, standby, gearshift, and analog current/charge-pump settings.
- Supervisor analog state: bandgap/reference regulator override and status, RTUNE configuration/results, and PMIX controls.
- Per-lane TX state: power states `P0`, `P0S`, `P1`, `P2`, RX-detect allowance, VBOOST allowance, DCC calibration control, timing windows, LBERT test pattern control, lane clock alignment, repeater/master-lane handshakes, and analog override outputs.
- Per-lane RX state: power states, AFE/clock/CDR/deserializer enables, VCO frequency/calibration reset and continuous calibration, CDR/DPLL setup, adaptation controls for ATT/VGA/CTLE/DFE/slicers, statistic match/counter machinery, termination, MPHY/PWM, signal detect, scope/IQ, and calibration DAC controls.

Reserved fields are explicitly present in many groups. Their masks make untouched-bit preservation important for read-modify-write users.

## Dependencies and Integration Points

This header fragment depends on the broader generated DCN ASIC register set:

- Companion address/register headers define the register offsets corresponding to the names used here.
- Common AMDGPU/DCN macros and register helpers interpret `*_SHIFT` and `*_MASK` symbols when packing and extracting fields.
- Other chunks of this same file complete register groups that are split by the requested line boundaries.
- Hardware programming sequences in DRM AMD display code depend on these constants matching the ASIC specification exactly.

The chunk has no include statements or local dependencies of its own in this range, but it is intended to be included by C sources or generated register tables that need DCN 4.1.0 bitfield definitions.

## Risks and Edge Cases

- Boundary split risk: `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` is incomplete at the start of this chunk; its earlier `MPLLA_*__SHIFT` definitions are above line 141917. `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2` is incomplete at the end; its `RESERVED_15_5__SHIFT` and all `_MASK` entries are below line 144310.
- Generated-header correctness risk: any typo in a mask/shift symbol, field width, or bit position can silently misprogram display PHY/PLL hardware. There is no type checking around preprocessor constants.
- Read-modify-write risk: many registers contain reserved fields. Callers must avoid writing arbitrary values into reserved masks unless the generated programming sequence explicitly owns the whole register.
- Override-enable pairing risk: many fields have adjacent `*_OVRD_EN`, `*_OVRD_IN_EN`, or self-clear-disable bits. Consumers need to set the enable/control bit consistently with the value bit; this chunk only declares the layout and cannot enforce sequencing.
- A/B and lane symmetry risk: MPLLA/MPLLB and TX/RX P-state groups are highly repetitive. Copy/paste or generated-table mismatches outside this header can accidentally pair an MPLLA field with an MPLLB register or use a P-state field from the wrong state.
- Partial-width timing risk: several timers split high bits across separate registers, such as TX VCM hold and VBOOST disable timing. Consumers must combine adjacent groups correctly.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` is in the previous chunk and is needed to see the complete set of shift definitions for that register.
- The remainder of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2` is in the next chunk and is needed to pair the visible shifts with masks.
- Register address definitions, generated block tables, and the actual driver call sites are outside this chunk, so this report cannot identify every runtime consumer of these macros.
- Any semantic meanings of field encodings, such as numeric timer units, PLL mode values, DFE tap encodings, or RTUNE state values, are not present in this header fragment and must be resolved from hardware specs, generated register databases, or driver programming sequences in other files.


### chunk_8df2f195cee6_0060 lines 144311-145870

# Chunk Research: chunk_8df2f195cee6_0060

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 144311-145870

## Scope

This chunk is the final slice of the generated DCN 4.1.0 shift/mask header. It contains `#define` constants for bit shifts and bit masks in `DPCSSYS_CR3_*` lane/debug registers, then ends the file with several empty `rdpcstx*_rdpcstxdebugind` address-block comments and the closing `#endif`.

The range is data-only C preprocessor content. It has no functions, structs, enums, inline helpers, or executable statements. The first visible lines are the tail of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2`, whose register comment and earlier fields are just before this chunk. After that boundary, the chunk covers complete analog TX/RX lane fields, raw-lane PCS/PMA transfer fields, FSM status/control fields, IRQ status/clear/mask fields, TX/RX control fields, ATE override fields, and the final `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_2` field group.

## APIs And Data Defined

- The public surface is a generated macro API. Each field has a `__SHIFT` macro and a matching `_MASK` macro named as `DPCSSYS_CR3_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR3_<REGISTER>__<FIELD>_MASK`.
- The chunk contains 1,389 visible `#define` lines. Most masks are 16-bit values with an `L` suffix, matching the 16-bit indexed PHY/debug register shape in this part of the file.
- Field groups use comment headers like `//DPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS`; consumers do not compile these comments, but they mark register grouping for reviewers and generated-diff tools.
- Visible analog TX groups include measurement override, power override, alternate bus, ATB measurement, DCC DAC/control, termination code/control, clock override, TX misc controls, mux selection, VREG control, and reserved registers.
- Visible analog RX groups include RX clock controls, CDR/deserializer controls, slicer and power controls, squelch, calibration muxes, ATB/regref measurement, VDAC ranges, CDR VREG, and RX VREG control.
- Visible raw-lane PCS groups include TX/RX override inputs, PCS inputs/outputs, RX adaptation ACK/FOM, equalization data, lane number, ATE override input, termination controls, RX phase-2 calibration, and late TX/RX override additions.
- Visible FSM groups include override controls, memory/status monitors, fast calibration/adaptation flags, common calibration statuses, DCC flags/status, lock bits, OCLA enables, TX EQ update status, and RX IQ phase offset.
- Visible IRQ groups include individual RX/TX reset/request/rate/pstate/adapt/phase-cal/loopback/DCC interrupt status bits, matching clear bits, and mask registers.
- Visible PMA and TX/RX control groups include MPLL lane/supervisor overrides, TX/RX PMA override outputs, mPHY override inputs/outputs, RX adaptation override outputs, TX/RX FSM enables, clock/DCC status, loss-of-signal mask timing, data-enable override timing, and OCLA controls.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow only when included by AMD display code that token-pastes register and field names into MMIO helper operations.

The typical consuming flow is:

1. DCN 4.1.0 code includes `dcn_4_1_0_offset.h` and this matching `dcn_4_1_0_sh_mask.h`.
2. Register helper macros resolve an offset from the offset header and a field position from this header.
3. `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, `REG_UPDATE`, or related helpers use the mask and shift to extract or update the selected field.
4. The resulting MMIO access programs or observes display PHY/lane state, IRQ state, firmware-visible DMUB state, clock state, or debug/control registers.

For this exact visible range, the likely control effects are indirect: enabling overrides, forcing TX/RX state, requesting resets, masking or clearing lane interrupts, selecting loopback/test paths, reading ACK/status fields, or changing calibration and adaptation behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define compile-time bit layout for hardware register fields. A consuming write can mutate PHY/lane hardware state, while a consuming read can decode hardware status.
- State represented by the field names includes TX/RX reset and request handshakes, power-state and low-power-disable values, data width/rate settings, MPLL selection/enables, TX beacon/async/data enables, RX adaptation controls, LOS thresholds, VCO/ref load values, equalization coefficients, termination controls, calibration flags, and IRQ mask/clear/status bits.
- Override pairs are common. Fields named `*_OVRD_VAL` or `*_REG` are usually paired with `*_OVRD_EN`, `OVRD_*`, or `*_OVRD_EN` fields; using only the value field without the enable field may have no hardware effect.
- Reserved and `NC*` fields are explicitly represented with masks. Consumers should preserve these bits unless hardware documentation says otherwise.

## Dependencies

- The matching offset definitions for this ASIC live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this file supplies field layout only, not register addresses.
- DCN 4.1.0 consumers include this header in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`.
- The generated register helpers depend on macro conventions such as `FD_MASK(reg, field)`, `FD_SHIFT(reg, field)`, and token-pasted `reg__field_MASK` / `reg__field__SHIFT` names.
- Related DPCS register offsets are visible in the DPCS 4.2.0 offset header family for many `DPCSSYS_CR3_*` names, but this chunk itself is the DCN 4.1.0 sh/mask contract.
- Hardware semantics are external to this generated header. The exact legal values for multi-bit fields like `RATE`, `WIDTH`, `PSTATE`, `IBOOST_LVL`, EQ taps, VCO load values, and calibration muxes require the ASIC register specification or consuming driver logic.

## Risks And Invariants

- Exact generated values are the main invariant. A wrong shift or mask can silently update the wrong bitfield in a PHY/debug register.
- Shift and mask pairs must agree. For example a field shifted by `0x8` with mask `0x0F00L` implies a four-bit field at bits 11:8; changing only one side breaks all helper extraction/update code.
- Token-pasted names are part of the API. Renaming a register, field, `__SHIFT` suffix, or `_MASK` suffix can break compilation even when numeric values are unchanged.
- Many groups contain override-enable gates. Misprogramming these fields can force lane TX/RX, PLL, adaptation, loopback, or calibration behavior away from hardware/FSM control.
- IRQ clear and mask fields are single-bit and similarly named to status fields. Mixing status, clear, and mask register field macros can acknowledge or suppress interrupts unexpectedly.
- The chunk starts mid-register at `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2`; chunk-local tooling must not treat the first visible macros as a complete group.
- The chunk closes the header with `#endif`. Concatenating or extracting this range alone is not a standalone valid replacement for the whole header.
- Reserved and `NC` masks are present and should not be assumed writable payload fields.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2` is before this chunk, including the comment header and earlier `__SHIFT` definitions.
- The include guard opening, license text, most earlier DCN 4.1.0 field definitions, and the register families preceding this CR3 lane/debug tail are outside this chunk.
- Actual register offsets for these field groups are outside this file's visible range and must be resolved from the matching generated offset headers and base-address macros.
- The driver code paths that decide when to program these lane, PMA, PCS, FSM, IRQ, and ATE fields are outside this chunk.
- The generated source database or ASIC specification that explains reserved bits, legal enumerations, and side effects is not present here.

