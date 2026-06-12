# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-reg.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b29c1b8fb0d9_0001: lines 1-4364
- chunk_9f37b1e1c21c_0002: lines 4365-8769
- chunk_d20b69a9aede_0003: lines 8770-10773

## Synthesized Findings

### chunk_b29c1b8fb0d9_0001 lines 1-4364

# Chunk Research: chunk_b29c1b8fb0d9_0001

Source path: `sources/linux/sound/soc/mediatek/mt8189/mt8189-reg.h`
Line range: 1-4364

## Scope

This chunk is the opening 4,364 lines of the MediaTek MT8189 ASoC register-definition header. It contains the SPDX/license header, include guard start, one small enum for memory interface pre-buffer sizes, and a large generated-style set of C preprocessor bitfield constants.

The chunk defines bit positions, unshifted masks, and shifted masks using the common `<FIELD>_SFT`, `<FIELD>_MASK`, and `<FIELD>_MASK_SFT` convention. It does not define executable functions, structs, inline helpers, register accessors, or the physical register address constants for these bitfield groups; the address constants appear later in the same header outside this chunk.

## APIs And Data Defined

- Public compile-time enum: `MT8189_MEMIF_PBUF_SIZE_32_BYTES`, `64_BYTES`, `128_BYTES`, `256_BYTES`, and `MT8189_MEMIF_PBUF_SIZE_NUM`.
- Top-level audio power and clock gates: `AUDIO_TOP_CON0` through `AUDIO_TOP_CON4` define power-down and clock-gate fields for MTKAIFV4, FM I2S, hardware gain blocks, side tone, CM0/CM1, PCM0, DL0 DAC/NLE/PREDIS, UL0/UL1 ADC, DMIC0/DMIC1, ETDM in/out, ASRC blocks, APLL tuners, and core audio clocks.
- Engine, sine generator, tuner, SPM, and monitor fields: `AUDIO_ENGEN_CON0*`, `AFE_SINEGEN_CON0..3`, `AFE_APLL1/2_TUNER_*`, reserve/config/monitor registers, and SPM request/ack bits for `DDREN`, infra, `VRF18`, `APSRC`, and `SRCCLKENA`.
- External and legacy serial interfaces: `AFE_CONNSYS_I2S_*` exposes I2S reset, clock polarity, loopback, mode, format, word length, source bypass, and enable fields. `AFE_PCM0_INTF_CON0/1` exposes PCM0 sync, bit/word length, master/slave, mode, format, loopback, BT/modem, and fixed-value settings.
- IRQ programming surface: global MCU/DSP/DSP2/SCP IRQ enables, status fields for IRQ0-IRQ26 and selected custom IRQs, common IRQ clear/miss-clear/count fields, per-IRQ `AFE_IRQ0_MCU_CFG0/1` through `AFE_IRQ26_MCU_CFG0/1`, custom IRQ0 config/counter fields, miss-flag monitors, and per-IRQ count monitors.
- Hardware gain blocks: shared `AFE_GAIN0..3` control, target, step, and current-value fields for gain enable, trigger, timeout, domain/rate selection, left/right targets, up/down step sizes, and current gain readback.
- ADDA downlink path: `AFE_ADDA_DL_*` covers DL source mode, saturation, output select, fade-in, mute/gain/source enables, per-channel gain, predis coefficients, SDM/DC compensation, SDM test/dither/auto-reset controls, DL monitors, and HBF/SCF tap configuration registers.
- NLE/DEM/side-tone/channel-merge blocks: DL NLE left/right configuration and monitors, NLE gain source selection, DEM/IDWA/scrambler/dither controls, side-tone filter control/coefficient/gain/monitor fields, and CM0/CM1 channel merge controls and monitors.
- ADDA uplink path: `AFE_ADDA_UL0_*` and `AFE_ADDA_UL1_*` define mostly identical UL source controls for DMIC/AMIC clocking, DMIC phase and two-wire mode, voice mode, IIR/ULCF enable, loopback, SDM level, source enable, gain/filter settings, sine/test inputs, debug counters, IIR coefficients, ULCF coefficient/config registers, and IP version monitors.
- Proximity and UL phase sync: proximity channel enables/selectors and `AFE_ADDA_ULSRC_PHASE_CON0..3` fields for UL0-UL3 and DMIC0/DMIC1 HCLK/FCLK phase selection, sync set bits, 1x enable selection, soft reset selection/enables, and FIFO channel selection.
- MTKAIF and MTKAIFV4 interfaces: MTKAIF0/1 monitor selectors, TX/RX protocol, bypass, clock inversion, sync word, FIFO response, voice/data mode, sync detection, delay controls, pad-top config, and MTKAIFV4 ADDA/ADDA6 TX/RX enable, input mode, channel enable, loopback, sync table, FIFO response, and monitor fields.
- ETDM interfaces: ETDM input blocks `ETDM_IN0/1_CON0..9` and monitors define enable, mode, format, bit/word/channel counts, relatch/domain, LRCK/BCK behavior, pinmux/output controls, masking/shifting, start-channel pairs, clock source/FS timing, AFIFO mode/reset/threshold, and monitor readback fields. ETDM output blocks `ETDM_OUT0/1/4_CON0..9` and monitors define the parallel output-side shape. The chunk ends at the start of `ETDM_0_3_COWORK_CON0`.

## Control Flow

There is no local runtime control flow. The header is a macro API used by MT8189 driver code to construct, mask, and decode MMIO register values.

Typical consuming flow is:

1. MT8189 ASoC source includes `mt8189-afe-common.h`, which includes this header.
2. Driver code chooses a register address constant from the later part of this header, such as `AFE_ADDA_DL_SRC_CON0`, `ETDM_IN0_CON0`, `ETDM_OUT0_CON0`, or `AFE_IRQ0_MCU_CFG0`.
3. Driver code combines fields from this chunk as `(value << FIELD_SFT)` and applies `FIELD_MASK_SFT` with `regmap_update_bits()`, `snd_soc_component_update_bits()`, DAPM supply declarations, or direct assembled writes.
4. Hardware state changes in the AFE, ADDA, MTKAIF, PCM/I2S, IRQ, clock, or ETDM block according to the programmed bits.

Examples visible in neighboring MT8189 code include `mt8189-dai-adda.c` using UL/DL source, MTKAIF, DMIC, SDM, and gain fields; `mt8189-dai-i2s.c` using ETDM in/out fields; `mt8189-dai-pcm.c` using PCM0 fields; and `mt8189-afe-clk.c` using audio clock and APLL tuner fields.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. Its constants describe mutable hardware state:

- Power/clock state for audio top, engine clocks, APLL tuners, DAC/ADC/DMIC/ETDM/PCM/ASRC-related gates.
- Serial interface state for PCM0, connsys I2S, MTKAIF0/1, MTKAIFV4, and ETDM in/out ports.
- Audio processing state for ADDA DL/UL sample-rate conversion, gain, mute, saturation, SDM, DC compensation, NLE, DEM, side-tone, channel merge, IIR coefficients, ULCF coefficient tables, and phase sync.
- Interrupt state for enable routing to MCU/DSP/DSP2/SCP, status bits, clear/miss-clear controls, sample-rate/domain selection, counters, and miss-flag monitors.

The main data invariant is numeric fidelity. A wrong `_SFT` or `_MASK_SFT` value compiles cleanly but can set or clear the wrong hardware field.

## Dependencies

- Included through `sources/linux/sound/soc/mediatek/mt8189/mt8189-afe-common.h`, which is used by MT8189 ASoC implementation files.
- Consumed by MT8189 driver code under `sources/linux/sound/soc/mediatek/mt8189/`, especially `mt8189-afe-clk.c`, `mt8189-dai-adda.c`, `mt8189-dai-i2s.c`, `mt8189-dai-pcm.c`, `mt8189-dai-tdm.c`, and `mt8189-afe-pcm.c`.
- Depends on Linux regmap and ASoC helper usage in consumers, but the header itself has no include dependency before these definitions.
- Address definitions for registers named in the comments, such as `AUDIO_TOP_CON0`, `AFE_ADDA_DL_SRC_CON0`, `ETDM_IN0_CON0`, `ETDM_OUT0_CON0`, `ETDM_0_3_COWORK_CON0`, and `AFE_IRQ0_MCU_CFG0`, are later in `mt8189-reg.h` outside this chunk.
- The hardware meaning is an MT8189 audio register contract. Similar field names appear in other MediaTek SoC headers, but values must be treated as MT8189-specific unless verified against hardware documentation or the generated source.

## Risks And Invariants

- Macro names are the public API. Renaming a field breaks consumers even when the numeric value is unchanged.
- Many fields are generic names reused for multiple sibling registers, for example UL0/UL1 IIR and ULCF coefficient macros, ETDM input/output template fields, and APLL tuner fields. In this chunk, repeated macro definitions are value-identical, so they do not create conflicting redefinitions; changing one instance without all matching instances would create compile warnings or semantic drift.
- Some templates intentionally share one set of field names across multiple register instances, such as `ETDM_IN0_CON0`/`ETDM_IN1_CON0` and `ETDM_OUT0_CON0`/`ETDM_OUT1_CON0`/`ETDM_OUT4_CON0`. Consumers must pair a generic field with the intended register address.
- Several fields are full-width `0xffffffff` payloads, not narrow bitfields. Consumers must not assume every `_MASK` is small or safe to combine with unrelated fields.
- The IRQ definitions are highly repetitive. Off-by-one errors in IRQ number, status bit, clear bit, or counter register selection can compile and only fail as lost, stuck, or misrouted interrupts.
- Power and clock polarity is not self-documenting. Fields named `PDN_*` are usually active power-down gates, while some clock/engine fields are enable bits; users must follow existing driver conventions rather than infer all fields as active-high enables.
- This header appears generated or vendor-derived. Manual cleanup or deduplication risks breaking alignment with the hardware register database and with later address definitions in the same file.

## Unresolved Cross-Chunk References

- The include guard and register bitfield definitions start here, but the closing `#endif` is outside this chunk.
- The physical register offset section begins later in the same file, after this chunk. Absolute MMIO addresses for all visible bitfield comments are unresolved within lines 1-4364.
- The chunk ends mid-definition of `ETDM_0_3_COWORK_CON0` after `ETDM_OUT0_SYNC_SEL_SFT`; its masks, additional ETDM output selection fields, and later cowork/connection fields continue in the next chunk.
- Later chunks define more MT8189 register field groups not visible here, including memory interfaces, interconnect/connection matrices, secure monitor fields, ASRC/GASRC, SoundWire phase, additional IRQ families, and `AFE_MAX_REGISTER`.
- The executable programming sequences, ordering constraints, reset delays, and runtime validation are in `.c` files such as `mt8189-dai-adda.c`, `mt8189-dai-i2s.c`, `mt8189-afe-clk.c`, and `mt8189-afe-pcm.c`; this chunk only supplies the field constants those paths use.


### chunk_9f37b1e1c21c_0002 lines 4365-8769

# Chunk Research: chunk_9f37b1e1c21c_0002

Source: `sources/linux/sound/soc/mediatek/mt8189/mt8189-reg.h`
Line range: 4365-8769

## Scope

This chunk is a register bitfield macro block for the MediaTek MT8189 ASoC audio front end. It does not define executable functions or data structures. Its public API surface is the C preprocessor names used by the rest of the driver with `regmap_write()` and `regmap_update_bits()`.

The range begins in the middle of `ETDM_0_3_COWORK_CON0` bitfields and ends in the middle of `AFE_SECURE_SRAM_CON0`; both boundaries depend on adjacent chunks for complete register coverage.

## APIs and Macro Surface

The chunk defines shift, unshifted mask, and shifted mask triples for many hardware registers:

- `*_SFT`: bit offset used when composing field values.
- `*_MASK`: unshifted field width.
- `*_MASK_SFT`: field mask already shifted into register position, commonly passed as the `mask` argument to `regmap_update_bits()`.

Major register groups visible in this chunk:

- ETDM cowork routing:
  - Tail of `ETDM_0_3_COWORK_CON0`.
  - Complete `ETDM_0_3_COWORK_CON1`.
  - Start of `ETDM_4_7_COWORK_CON0`.
  - These fields select data, sync, and slave/master routing among ETDM input and output blocks.
- DisplayPort/HDMI/TDM output:
  - `AFE_DPTX_CON`, `AFE_DPTX_MON`.
  - `AFE_TDM_CON1`, `AFE_TDM_CON2`, `AFE_TDM_CON3`, `AFE_TDM_OUT_MON`.
  - `AFE_HDMI_CONN0`, HDMI buffer base/current/end registers, and `AFE_HDMI_OUT_CON0`.
- CBIP/interconnect controls and monitors:
  - `AFE_CBIP_CFG0`, slave decoder monitor registers, and slave mux monitor controls.
- Memory interface control blocks:
  - `AFE_MEMIF_CON0`, `AFE_MEMIF_ONE_HEART`.
  - Playback/download MEMIFs: `AFE_DL0` through `AFE_DL8`, `AFE_DL_24CH`, `AFE_DL23`, `AFE_DL24`, `AFE_DL25`.
  - Capture/uplink MEMIFs: `AFE_VUL0` through `AFE_VUL10`, `AFE_VUL24`, `AFE_VUL25`, `AFE_VUL_CM0`, `AFE_VUL_CM1`.
  - ETDM input MEMIFs: `AFE_ETDM_IN0`, `AFE_ETDM_IN1`.
  - Per-channel monitor fields for VUL and DL 24-channel paths.
- Secure/protection controls:
  - `AFE_SRAM_BOUND`.
  - `AFE_SECURE_CON0`, `AFE_SECURE_CON1`.
  - `AFE_SE_SECURE_CON0` through `AFE_SE_SECURE_CON3`.
  - `AFE_SE_PROT_SIDEBAND0` through `AFE_SE_PROT_SIDEBAND3`.
  - `AFE_SE_DOMAIN_SIDEBAND0` through `AFE_SE_DOMAIN_SIDEBAND9`.
  - Sideband monitor registers.
  - `AFE_SECURE_CONN0`, `AFE_SECURE_CONN_ETDM1`, `AFE_SECURE_CONN_ETDM2`.
  - First part of `AFE_SECURE_SRAM_CON0`.

The actual register address macros for these named registers are not in this chunk; they appear later in the same header. For example, searched references show addresses for `ETDM_0_3_COWORK_CON0`, `AFE_DPTX_CON`, `AFE_TDM_CON1`, `AFE_CBIP_CFG0`, `AFE_HDMI_OUT_CON0`, secure sideband registers, and `AFE_SECURE_SRAM_CON0` in later lines of `mt8189-reg.h`.

## Control Flow

There is no runtime control flow in this chunk. It supports runtime control flow in sibling driver files by providing symbolic bit positions.

Visible downstream usage includes:

- `mt8189-dai-i2s.c` configures ETDM cowork routing:
  - `ETDM_IN0_SLAVE_SEL_*` on `ETDM_0_3_COWORK_CON0`.
  - `ETDM_IN1_SLAVE_SEL_*` on `ETDM_0_3_COWORK_CON1`.
  - `ETDM_OUT0_SLAVE_SEL_*` and `ETDM_OUT1_SLAVE_SEL_*` on `ETDM_0_3_COWORK_CON0`.
- `mt8189-dai-tdm.c` configures TDM/DPTX/HDMI paths:
  - Writes `AFE_TDM_CON1` using `LEFT_ALIGN_SFT`, `WLEN_SFT`, `CHANNEL_NUM_SFT`, `CHANNEL_BCK_CYCLES_SFT`, and `LRCK_TDM_WIDTH_SFT`.
  - Updates `AFE_DPTX_CON` using `DPTX_CHANNEL_ENABLE_*`, `DPTX_CHANNEL_NUMBER_*`, `DPTX_16BIT_*`, and `DPTX_ON_*`.
  - Writes `AFE_TDM_CON2` using `ST_CH_PAIR_SOUT0..3_SFT`.
  - Updates `AFE_HDMI_OUT_CON0` using `HDMI_CH_NUM_*` and `HDMI_OUT_ON_*`.
- `mt8189-afe-pcm.c` uses:
  - `AFE_CBIP_CFG0` with a literal mask/value for the low bit.
  - `AFE_MEMIF_CON0` with `CPU_HD_ALIGN_*`.

Most MEMIF and secure/protection fields in this chunk are declarations only in the observed local searches; their runtime users may be in other chunks, generated tables, downstream vendor code, or not yet wired into this subset.

## State and Data Model

The state represented by this chunk is hardware register state:

- Routing state: ETDM cowork fields decide which ETDM masters, slaves, data lanes, and sync sources are connected.
- Stream format state: TDM, HDMI, DPTX, and MEMIF controls encode enable bits, channel counts, word lengths, alignment, HD mode, min/max burst length, sample-rate domain selection, and buffer size.
- DMA pointer state: each MEMIF has base, current, and end pointer fields. Many base/end low registers start at bit 4 with separate MSB registers, implying alignment requirements and extended address width.
- FIFO/buffer monitor state: repeated `BUF_EMPTY`, `BUF_FULL`, `MEM_REQ_PENDING`, `MEM_ADDR_DIFF`, and sync-agent/memory flags expose live MEMIF status.
- Security state: secure/non-secure read/write enables, secure engine enable bits, HPROT bits, HDOMAIN values, and secure connection masks define access control and sideband attributes for playback, capture, ETDM, TDM, SPDIF, HDMI, and SRAM.

The repeated MEMIF pattern is consistent across DL/VUL/ETDM_IN instances:

- `*_BASE_MSB`, `*_BASE`, `*_CUR_MSB`, `*_CUR`, `*_END_MSB`, `*_END`.
- Optional `*_RCH_MON` and `*_LCH_MON`.
- `*_CON0` with an enable bit near bit 28 and format/buffer/domain controls below it.
- `*_MON0` with generic monitor field names reused across instances.

## Dependencies

Compile-time dependencies:

- This header depends only on the C preprocessor. It uses integer constants and left shifts; no types or functions are introduced in this chunk.
- Consumers must include this header before using the bitfield names.

Runtime dependencies through consumers:

- Linux regmap API: consumers pass `*_MASK_SFT` masks and shifted values to `regmap_update_bits()`.
- ALSA SoC driver paths in the MT8189 directory use these macros to program audio hardware.
- Correct behavior depends on matching these macro names to later register-address macros in the same header and to actual silicon register layout.

Cross-file dependencies observed:

- `mt8189-dai-tdm.c` depends on TDM, DPTX, and HDMI field definitions from this chunk.
- `mt8189-dai-i2s.c` depends on ETDM cowork field definitions from this chunk.
- `mt8189-afe-pcm.c` depends on `AFE_MEMIF_CON0` field definitions and direct register names associated with this chunk.

## Risks and Oddities

- Duplicate macro names are intentionally or accidentally reused for monitor fields. Examples include `BUF_EMPTY_*`, `BUF_FULL_*`, `ENABLE_SYNC_MEM_*`, `ENABLE_SYNC_AGENT_*`, `MEM_ADDR_DIFF_*`, `MEM_REQ_PENDING_*`, `MEM_HW_WEN_*`, and several `AFE_DOMAIN_SIDEBAN*_MON_*` names. Because C macros are global within a translation unit, this is only safe when duplicate definitions are textually identical; any future per-register variation would trigger redefinition warnings or silently hide intended specificity.
- Generic names such as `RESERVED_01_*` and `RESERVED_02_*` are also reused. They are poor public macro names because they carry no register prefix and can collide with other chunks.
- The monitor sideband block appears to use repeated macro names under different register comments. For example, `AFE_DOMAIN_SIDEBAN0_MON_*` appears under both protection/domain monitor comments and later domain sideband monitor comments. The spelling is `SIDEBAN`, not `SIDEBAND`, which must be preserved for existing consumers but is easy to mistype.
- There is an apparent naming inconsistency in `AFE_SE_DOMAIN_SIDEBAND6`: `VU25_HDOMAIN_*` lacks the `L` used by nearby `VUL25` naming. This may mirror an upstream generated header or may be a typo. A consumer expecting `VUL25_HDOMAIN_*` would not compile.
- Chunk boundaries split register definitions. The first visible lines continue `ETDM_0_3_COWORK_CON0` from the previous chunk; this chunk does not include the opening register comment. The final visible lines stop inside `AFE_SECURE_SRAM_CON0`; the rest of that register and following secure SRAM definitions are in the next chunk.
- Address macros are separated from field macros later in the same header. Researching only this chunk cannot verify every field comment against its address define.
- Many fields are security-sensitive. Incorrect values for secure/non-secure read/write enables, HPROT, HDOMAIN, or secure connection masks could expose protected audio paths or block legitimate DMA access.
- DMA base/end fields use split MSB/low fields and low-register shifts such as bit 4 for many base/end addresses. Consumers must preserve alignment and combine high/low address bits correctly.

## Unresolved Cross-Chunk References

- The complete `ETDM_0_3_COWORK_CON0` definition starts before line 4365. Earlier fields such as output data/sync selectors are only partly visible at this chunk boundary.
- `AFE_SECURE_SRAM_CON0` continues after line 8769; read/write enable fields for lower SRAM slots continue beyond this range, followed by `AFE_SECURE_SRAM_CON1` and likely related secure SRAM controls.
- Register address definitions for all field groups are later in `mt8189-reg.h`, outside this chunk. These are needed to fully map bitfields to offsets.
- Many `DL*`, `VUL*`, `ETDM_IN*`, secure, HPROT, and HDOMAIN field macros are not used by the searched local driver snippets. Their consumers may be elsewhere in the oversized file, outside the requested line range, or in downstream code not present in this subset.
- The file-wide include guards, license header, enum definitions, and surrounding macro conventions are outside this chunk and should be considered by the final per-file report.


### chunk_d20b69a9aede_0003 lines 8770-10773

# Chunk Research: chunk_d20b69a9aede_0003

Source path: `sources/linux/sound/soc/mediatek/mt8189/mt8189-reg.h`
Line range: 8770-10773

## Scope

This chunk is a macro-only section of the MediaTek MT8189 AFE register header. It contains no functions, structs, enums, storage definitions, or executable statements. Its API surface is entirely C preprocessor constants for register bit positions, bit masks, shifted masks, register offsets, and final register-map limits.

The range starts in the middle of the `AFE_SECURE_SRAM_CON0` non-secure SRAM access bitfield family, then defines `AFE_SECURE_SRAM_CON1`, secure/non-secure connection mask fields, secure output-select fields, monitor masks, `AFE_GASRC0_NEW_*` bitfields, and the main AFE register offset map from `AUDIO_TOP_CON0` through IRQ/custom IRQ registers. It ends with `AFE_MAX_REGISTER`, IRQ status/count helper constants, and the header `#endif`.

## APIs And Data Defined

- Secure SRAM access field macros:
  - Lines 8770-8811 finish `SRAM_READ_EN*_NS` and `SRAM_WRITE_EN*_NS` masks for non-secure SRAM access bits 0-7; bits 8-15 are before this chunk.
  - Lines 8814-8909 define `SRAM_READ_EN*_S` and `SRAM_WRITE_EN*_S` for secure SRAM access bits 0-15.
  - Each field uses the local convention `<FIELD>_SFT`, `<FIELD>_MASK`, and `<FIELD>_MASK_SFT`.
- Secure connection mask field macros:
  - `AFE_SE_CONN_INPUT_MASK0..7` expose full-width `SECURE_INTRCONN_I*` masks for input ranges `I0_I31` through `I224_I256`.
  - `AFE_NON_SE_CONN_INPUT_MASK0..7` expose matching full-width `NORMAL_INTRCONN_I*` masks for non-secure input ranges.
  - `AFE_SE_CONN_OUTPUT_SEL0..7` expose full-width `SECURE_INTRCONN_O*` masks for output ranges `O0_O31` through `O224_O256`.
- Monitor-mask field macros:
  - Full-width monitor fields are defined for `AFE_PCM0_INTF_CON1_MASK_MON`, `AFE_PCM0_INTF_CON0_MASK_MON`, `AFE_CONNSYS_I2S_CON_MASK_MON`, `AFE_MTKAIF0_CFG0_MASK_MON`, `AFE_MTKAIF1_CFG0_MASK_MON`, `AFE_ADDA_UL0_SRC_CON0_MASK_MON`, and `AFE_ADDA_UL1_SRC_CON0_MASK_MON`.
  - The offset map later includes a nearby but not identical monitor subset: `AFE_PCM0_INTF_CON1_MASK_MON`, `AFE_CONNSYS_I2S_CON_MASK_MON`, MTKAIF monitors, `AFE_ADDA_UL0_SRC_CON0_MASK_MON`, and DMIC mask monitors.
- `AFE_GASRC0_NEW_*` field macros:
  - `AFE_GASRC0_NEW_CON0` defines ASRC/GASRC enable and channel-set control bits such as `ONE_HEART`, short-delay coefficient selection, output 16-bit mode, IIR history clear, mono mode, output/input sample-rate selectors, IIR enable/stage, stream clear, channel-set enable, coefficient SRAM control, and ASM enable.
  - `AFE_GASRC0_NEW_CON1..4` define 24-bit `ASM_FREQ_0..3` values.
  - `AFE_GASRC0_NEW_CON5..14` define calibration/source selection, soft reset, frequency calibration control/status, denominator/result registers, coefficient SRAM data/address, ring debug readout, and auto-reset thresholds.
  - `AFE_GASRC0_NEW_IP_VERSION` exposes a full-width IP version field.
- Register offset macros:
  - Lines 9246 onward begin a flat MMIO offset map. Top-level audio, sine generator, APLL tuner, SPM/VCORE/VLP, CONNSYS I2S, PCM, gain, ADDA playback, downlink filters, downlink ADC/SDM, CM, uplink ADDA/DMIC, phase clock, MTKAIF, pad, ETDM, TDM/HDMI, connection matrix, memory interface, secure, ASRC/GASRC, SoundWire phase, and IRQ blocks are all assigned byte offsets.
  - Repeated families include `AFE_GAIN0..3`, `AFE_ADDA_DMIC0/1`, `ETDM_IN0/1`, `ETDM_OUT0/1/4`, `AFE_CONN###_*`, `AFE_DL*`, `AFE_VUL*`, `AFE_GASRC0..4`, and several IRQ banks.
  - The register-offset API is consumed directly by regmap callers; e.g. `AFE_IRQ_MCU_EN`, `AFE_IRQ_MCU_STATUS`, `AFE_IRQ0_MCU_CFG0`, and `AFE_MAX_REGISTER` are referenced by the MT8189 PCM driver.
- Final helper constants:
  - `AFE_MAX_REGISTER` aliases `AFE_CUSTOM_IRQ_MCU_DSP_WLA_EN`, making the final visible IRQ enable register the declared regmap ceiling.
  - `AFE_IRQ_STATUS_BITS` is `0x7FFFFFF`, limiting common IRQ status handling to 27 bits.
  - `AFE_IRQ_CNT_SHIFT` and `AFE_IRQ_CNT_MASK` define a 24-bit IRQ counter field.

## Control Flow

There is no direct C control flow in this range. Runtime behavior occurs when other driver files include this header and pass these constants to `regmap_read()`, `regmap_write()`, or `regmap_update_bits()`.

The visible integration paths are:

- Regmap setup in `mt8189-afe-pcm.c` uses `AFE_MAX_REGISTER` as `.max_register` and `.num_reg_defaults_raw`, so the final offset defined here shapes the addressable cache/register window for the whole AFE block.
- The MT8189 volatile-register callback lists selected offsets from this chunk, including monitor registers, `AFE_GASRC0_NEW_CON*`, IRQ enable/configuration registers, and selected memory-interface control registers. Those choices determine which hardware state bypasses or refreshes regcache.
- The IRQ handler reads `AFE_IRQ_MCU_EN`, `AFE_CUSTOM_IRQ_MCU_EN`, `AFE_IRQ_MCU_STATUS`, and `AFE_CUSTOM_IRQ_MCU_STATUS`, then masks status values with `AFE_IRQ_STATUS_BITS` before dispatching active audio IRQs.
- ADDA/DMIC code uses offset constants such as `AFE_ADDA_DMIC0_SRC_CON0`, `AFE_ADDA_DMIC1_SRC_CON0`, and DMIC IIR coefficient offsets for capture path setup and DAPM supplies.
- DAPM route definitions use `AFE_CONN###_*` offsets from this register map together with connection bitfield constants defined elsewhere in the same header.

## State And Data Effects

- The chunk itself creates no runtime state and has no direct side effects.
- These macros describe mutable MMIO hardware state in the MT8189 audio front end:
  - Secure SRAM and secure-connection registers control secure versus normal access paths for SRAM and AFE interconnect inputs/outputs.
  - Monitor registers expose readback or mask-observation state for secure policy and selected audio interfaces.
  - GASRC fields control sample-rate conversion, calibration, coefficient SRAM access, soft reset, and hardware status readout.
  - Register offsets define stateful blocks for PCM, I2S/CONNSYS, gains, ADDA playback/capture, DMIC capture, MTKAIF, ETDM/TDM/HDMI, connection matrix routing, memory FIFOs, secure sideband, ASRC/GASRC, SoundWire phase, and IRQ generation.
- The memory-interface families (`AFE_DL*`, `AFE_VUL*`, ETDM/HDMI memif offsets) define base/current/end pointers, control registers, channel monitors, and memory upper-bound registers. Correct programming affects DMA buffer boundaries and audio data movement.
- IRQ offsets and helper masks define which interrupts are enabled for MCU/DSP/SCP domains, how status is read, and how counter fields are interpreted.

## Dependencies

- Consumers depend on Linux kernel regmap APIs and ASoC MediaTek driver code that include this header.
- The register offsets are meaningful relative to the AFE base MMIO address owned by the MT8189 platform driver; this chunk does not define the base address.
- Bitfield macros depend on hardware naming and register layout generated or transcribed from the MT8189 AFE specification. Their values must match silicon.
- The chunk depends on earlier lines of `mt8189-reg.h` for:
  - The include guard start and the final `#endif` context.
  - Many bitfield constants for top/audio/ADDA/DMIC/ETDM/connection registers whose offsets appear here.
  - The first half of `AFE_SECURE_SRAM_CON0` non-secure SRAM access fields.
- Downstream code depends on the exact macro names rather than typed wrappers; renames or offset changes break compile-time references or silently retarget MMIO.

## Risks And Invariants

- The register map must remain 4-byte aligned. Regmap is configured with a 4-byte stride, and every offset in this chunk follows that convention.
- `AFE_MAX_REGISTER` is a critical boundary. If a new later register is added without updating this alias, regmap may reject or fail to cache accesses beyond the declared range; if it is set too high, the default cache size grows unnecessarily.
- `AFE_IRQ_STATUS_BITS` gates interrupt dispatch. A wrong mask can drop valid IRQs or report reserved bits as active IRQs.
- Full-width masks such as `0xffffffff << 0` rely on the target type width used by consumers. They are conventional in this header but should be used through unsigned/regmap-style values to avoid signedness surprises in new code.
- Repeated register families are easy to mis-edit. Numeric suffixes in `AFE_CONN###_*`, `AFE_DL*`, `AFE_VUL*`, `AFE_GASRC*`, and IRQ banks must stay synchronized with hardware block numbering and offset spacing.
- Secure SRAM/interconnect fields are security-sensitive. Accidentally using secure masks in normal paths, or normal masks in secure paths, could expose or block audio SRAM/interconnect access across expected security domains.
- Memory-interface base/current/end registers are paired state. Consumers must preserve MSB/low-word relationships and update base/end/control sequencing consistently outside this header.
- Some monitor and status registers are read-only or volatile in practice. Treating them as cached writable registers can stale-read hardware state or generate invalid writes.

## Unresolved Cross-Chunk References

- The chunk starts at line 8770 inside `AFE_SECURE_SRAM_CON0`; non-secure SRAM bits 8-15 and the register comment/header are in the previous chunk.
- Many offset constants defined here point to bitfield macros outside this line range, including top clock gates, PCM/ADDA/DMIC/ETDM fields, connection-matrix bit names, and IRQ enable/status field masks.
- `AFE_ASRC_NEW_CON0..14` offsets are present, but the ASRC field definitions are before this chunk; only GASRC0 field definitions are visible here.
- GASRC1 through GASRC4 offsets are present, but this chunk only defines `AFE_GASRC0_NEW_*` bitfields. Consumers may intentionally reuse GASRC0-style field names for sibling instances, but that relationship is not proven by this chunk alone.
- The volatile-register allowlist in `mt8189-afe-pcm.c` includes only selected offsets from this range; the full rationale for volatile versus cached registers is outside this header.
- Hardware sequencing for secure-domain setup, memif pointer updates, ASRC/GASRC calibration, and IRQ acknowledgement is not documented in this macro-only chunk and must be recovered from adjacent driver code or the MT8189 register specification.

