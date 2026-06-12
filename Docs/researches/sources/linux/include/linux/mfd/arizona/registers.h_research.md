# Research: sources/linux/include/linux/mfd/arizona/registers.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5417ff399eb5_0001: lines 1-4706
- chunk_2399a43ea239_0002: lines 4707-8160

## Synthesized Findings

### chunk_5417ff399eb5_0001 lines 1-4706

# Chunk Research: chunk_5417ff399eb5_0001

Source path: `sources/linux/include/linux/mfd/arizona/registers.h`
Line range: 1-4706

## Scope

This chunk covers the start of the Arizona MFD register definition header. It contains the SPDX/license banner, the `_ARIZONA_REGISTERS_H` include guard, a large register-address map, and the beginning of the generated field-definition map.

The visible API is entirely preprocessor constants. There are no functions, structs, enums, executable statements, or local include directives. Within lines 1-4706 there are 3,499 `#define` lines and 297 visible register field grouping comments. The register-address section runs from low control/status registers through DSP4 register blocks. The field-definition section starts at line 1190 and continues through part of `R1526 (0x5F6) - SLIMbus TX Channel Enable`; the chunk ends at `ARIZONA_SLIMTX4_ENA_SHIFT`, so the rest of that register's field macros continue in the next chunk.

## APIs And Data Contract

The header exports two related C preprocessor APIs:

- Register address constants named `ARIZONA_<BLOCK_OR_REGISTER>` mapped to numeric register offsets, such as `ARIZONA_SOFTWARE_RESET`, `ARIZONA_SYSTEM_CLOCK_1`, `ARIZONA_AIF1_BCLK_CTRL`, `ARIZONA_SLIMBUS_RX_CHANNEL_ENABLE`, and DSP control/status registers.
- Field constants named `ARIZONA_<FIELD>`, `ARIZONA_<FIELD>_MASK`, `ARIZONA_<FIELD>_SHIFT`, and `ARIZONA_<FIELD>_WIDTH`. Single-bit fields often have both a raw bit constant and mask/shift/width metadata; multi-bit fields usually expose mask/shift/width only.

Consumers use these names with regmap, ASoC component helpers, MFD IRQ handling, regulator drivers, and codec-specific register tables. The address constants identify registers for reads, writes, cache tables, volatility tables, and DAPM/control metadata. The field constants define how callers update individual bits through masks and shifts.

The contract is textual and numeric. A macro rename breaks compile-time users; a wrong mask, shift, width, or address silently targets the wrong hardware state. Repeated generic field macros such as `ARIZONA_IN_VU` and `ARIZONA_OUT_VU` are intentionally reused across many channel registers with the same bit position.

## Register Address Families

The address map in this chunk covers these visible hardware areas:

- Device/control interface: software reset, device revision, SPI/I2C configuration/status, write sequencer controls/PROM, wake and sequence controls.
- Signal generators and effects: tone generator, PWM drive, comfort noise generator, haptics, DRE/EDRE, DAC AEC, noise gate, PDM speaker controls, DAC compensation.
- Clocking and rate management: 32 kHz clock, system clock, sample-rate registers and status, async clock/rates, output clocks, rate estimator, dynamic frequency scaling, FLL1/FLL2 control/synchronizer/spread-spectrum/GPIO clock blocks.
- Power and detection: mic charge pump, LDO1/LDO2, mic bias controls, headphone short/flywheel status, accessory/headphone/mic/jack detection, isolation control.
- Audio I/O: input enables/rates/volumes/HPF/analog/DMIC controls, output enables/status/rates/path config/volumes/noise-gate source selection.
- Digital audio interfaces: AIF1, AIF2, AIF3 BCLK, TX/RX pins, rate, format, BCLK rate, frame slot controls, channel enables, and force-write registers.
- Digital routing and processing: mixer input source/volume banks for PWM, mic/noise, outputs, AIF TX, SLIMbus TX, SPDIF TX, EQ, DRC, HPLP, DSP, ASRC, and ISRC paths.
- GPIO/IRQ and processing blocks: GPIO controls, pad controls, interrupt/IRQ/AOD status and masks, EQ/DRC/HPLPF/ASRC/ISRC controls, ANC/FCL/FCR coefficient ranges, and DSP1-DSP4 control/DMA/status/scratch registers.

## Field Definition Families

The field-definition section covers register fields from `R0` through the start of `R1526`. Key groups include:

- Reset and interface fields: software reset device ID, revision ID, SPI/I2C auto-increment, busy status, write sequencer start/abort/enable/current index/default-load/PROM write fields.
- Sequencing and wake fields: wake edges for jack detect, GP5, and MICD clamp; write-sequencer trigger enables; spare triggers; sample-rate and always-on trigger sequence address fields.
- Generators and haptics: tone/PWM rates, enable/override bits, levels, comfort noise rate/gain/enable, haptics one-shot control/status and phase intensity/duration fields.
- Clocking and FLLs: 32 kHz/system/async clock source/frequency/enable fields, sample-rate programming/status, output clock dividers/selectors, rate estimator controls, FLL1/FLL2 N/theta/lambda/fratio/outdiv/ref/sync/spread-spectrum/GPIO divider fields.
- Power and analog detection: charge-pump and LDO enable/discharge/bypass/voltage fields, mic-bias voltage/rate/fast/enable fields, headphone short/flywheel status, accessory mode/source, headphone impedance measurement, MICD configuration/result/status, jack detect enables.
- ADC/input path: input channel enables, input rate/ramp/HPF, IN1-IN4 HPF/OSR/DMIC supply/mode/single-ended/PGA volume fields, ADC digital mute/volume/update fields, and DMIC delay controls.
- DAC/output path: OUT1-OUT6 enables/status, output rate/ramp, output low-power/OSR/mono/ANC/PGA fields, DAC mute/volume/update fields, volume limits, and noise-gate source fields.
- DRE/EDRE and speaker/output protection: DRE channel enables/control thresholds, EDRE threshold enables, AEC loopback, noise gate hold/threshold/enable, PDM speaker mute/format controls, headphone short-circuit enables, DAC/AEC compensation fields.
- AIF/SPDIF/SLIMbus: AIF1/AIF2/AIF3 BCLK polarity/force/master/frequency, TX/RX LRCLK controls, rate/format/BCLK-per-frame, slot word length/slot length/channel slot assignment, TX/RX enables, force-write bits, SPDIF control/channel-status fields, SLIMbus framer gear, SLIMbus RX/TX rates, and the start of SLIMbus RX/TX channel enable fields.

## Control Flow

This chunk defines no local control flow. Runtime behavior is created by consumers that include this header and use the constants in register operations. A typical path is:

1. A codec, MFD, IRQ, regulator, or platform driver selects an Arizona register address macro.
2. The driver computes a value or mask using visible field constants.
3. The driver calls regmap or ASoC helper APIs to read, write, or update bits.
4. Hardware state changes in the selected Arizona codec block.

The header does not encode sequencing, delays, polling rules, read-only/write-one-to-clear semantics, cacheability, volatility, or reset values. Those behaviors live in chip tables and drivers such as Arizona MFD core/IRQ code, codec drivers, and regulator drivers.

## State And Semantics

The state represented here is hardware register layout, not software-owned storage. Address macros point into the Arizona register map, and field macros describe bit locations inside 16-bit register values. Many names imply direct hardware state:

- `*_ENA`, `*_MUTE`, `*_BYPASS`, `*_DISCH`, `*_START`, `*_ABORT`, `*_FRC_WR`, and `*_CTRL_UPD` are control bits with likely hardware side effects.
- `*_STS`, `*_BUSY`, `*_DONE`, `*_VALID`, and output/input enable status fields are readback/status fields.
- `*_RATE`, `*_SRC`, `*_DIV`, `*_FREQ`, `*_VOL`, `*_LVL`, `*_THETA`, `*_LAMBDA`, and `*_SLOT` fields carry multi-bit configuration values.
- The AIF and SLIMbus enable/rate/slot fields describe digital audio transport state; they interact with DAI setup in codec drivers.
- Power, FLL, clock, mic-bias, LDO, headphone-detect, and MICD fields likely have ordering constraints that are not visible in this header.

Some constants are variant-specific or duplicated. For example, `WM8998_HP_RATE_*` appears alongside generic `ARIZONA_HP_RATE_*`, and `R1088 (0x440) - DRE Enable` has both generic and WM8998-specific field layouts. Consumers must select fields compatible with the active chip.

## Dependencies

Visible direct dependencies are minimal: this chunk has only a header guard and preprocessor definitions. Functional dependencies are external:

- Linux regmap APIs and register cache/volatility tables consume the address constants.
- ASoC codec drivers including `arizona.c`, `wm5102.c`, `wm5110.c`, `wm8997.c`, `wm8998.c`, and `cs47l24.c` consume clock, DAI, mixer, input/output, and volume fields.
- MFD drivers such as `arizona-core.c`, `arizona-irq.c`, and chip table files use reset, interrupt, status, readable/volatile, and default register definitions.
- Regulator drivers such as `arizona-ldo1.c` and `arizona-micsupp.c` use LDO, mic-supply, and power-control constants.
- Platform quirk code may use the same register definitions for board-specific Arizona setup.

The field definitions depend on the earlier address constants in the same file for their register context. The next and previous chunks are needed for the complete header guard closure, later field definitions, and any constants after `R1526`.

## Risks And Edge Cases

- The file is large and mechanically structured; manual edits to one constant can compile cleanly while corrupting hardware behavior.
- Address constants and field constants are both global preprocessor names. Duplicate definitions with identical values are tolerated by the preprocessor, but changing one reused macro such as `ARIZONA_IN_VU` or `ARIZONA_OUT_VU` affects many channel-specific users.
- Variant-specific fields are mixed into the same header. Using a WM8998-only field layout on another Arizona-family part can program the wrong bits.
- Several hardware areas exposed here require sequencing not encoded by the macros: FLL programming, system/async clock switching, write sequencer start/abort, LDO/mic-bias/charge-pump control, headphone and microphone detection, DRE/EDRE, AIF slot setup, and SLIMbus channel enables.
- Register comments and field comments are generated metadata, not type safety. There are no compile-time assertions that masks match widths and shifts or that values passed by consumers fit inside the field width.
- The chunk ends mid-register: `ARIZONA_SLIMTX4_ENA_WIDTH`, `SLIMTX3` through `SLIMTX1`, and subsequent SLIMbus port-status fields are not visible in this range.

## Unresolved Cross-Chunk References

- The next chunk is required to complete `R1526 (0x5F6) - SLIMbus TX Channel Enable`; this chunk stops after `ARIZONA_SLIMTX4_ENA_SHIFT`.
- The next chunk is also required for `R1527 (0x5F7) - SLIMbus RX Port Status`, `R1528 (0x5F8) - SLIMbus TX Port Status`, mixer field definitions, interrupt field definitions, DSP field definitions, and the closing `#endif`.
- Runtime interpretation of address macros depends on chip-specific regmap defaults, readable/volatile ranges, and reset values in Arizona table files outside this header.
- Runtime sequencing and safety rules for clocks, FLLs, power rails, DAI setup, detection blocks, and SLIMbus/SPDIF transports are defined by driver code and hardware documentation outside this chunk.
- The authoritative generator or hardware register specification for this header is not visible in the requested range, so semantic details beyond names, comments, masks, shifts, and widths remain externally defined.


### chunk_2399a43ea239_0002 lines 4707-8160

# Chunk Research: chunk_2399a43ea239_0002

Source path: `sources/linux/include/linux/mfd/arizona/registers.h`
Line range: 4707-8160

## Scope

This chunk is a generated-style portion of the Arizona MFD register header. It contains C preprocessor constants for bit values, masks, shifts, and widths for Wolfson/Cirrus Arizona codec register fields. The range begins in the tail of the SLIMbus TX enable definitions from the previous register block, then covers SLIMbus port status, IRQ control, GPIO/pad control, interrupt status/mask/raw-status blocks, always-on detection IRQs, audio processing controls, sample-rate converters, clock control, ADC reformatter fields, and the first DSP1 control/status fields. It ends at the file-level `#endif`.

There are no functions, structs, enums, inline helpers, or executable statements in this range. The public surface is 2,683 visible `#define` lines grouped under 186 register-comment headings.

## APIs And Data Defined

- SLIMbus field macros include the chunk-boundary tail of `ARIZONA_SLIMTX4_ENA_WIDTH` through `ARIZONA_SLIMTX1_ENA_WIDTH`, then complete RX/TX port status fields for ports 1-8 in `R1527` and `R1528`.
- IRQ and pad setup fields include `ARIZONA_IRQ_POL`, `ARIZONA_IRQ_OP_CFG`, `ARIZONA_GP_DBTIME_*`, `ARIZONA_SW1_MODE_*`, pull-up/pull-down controls for LDO1 enable, MCLK pins, reset/address/MICD pins, DMIC data pins, and AIF1/AIF2/AIF3 RX/BCLK/LRCLK pins.
- Primary IRQ1 status and mask blocks define `*_EINT1` and `IM_*_EINT1` fields for GPIOs, DSP RAM ready/IRQ events, clock/FLL/ASRC/DRC/HP/MIC/speaker/error conditions, boot/DCS completion, and headphone/speaker short-circuit events.
- IRQ2 mirrors many IRQ1 concepts as `*_EINT2` and `IM_*_EINT2`, but the visible DSP status-2 group is smaller than IRQ1: it includes `DSP1_RAM_RDY`, `DSP_IRQ1`, and `DSP_IRQ2` rather than the full DSP1-4/DSP_IRQ1-8 set.
- Several `ARIZONA_V2_*` and `ARIZONA_V2_IM_*` alternate-layout macros define shifted bit positions for later devices. They cover moved AIF, CTRLIF, mixer dropped sample, async/sysclk low, ISRC config, and ASRC config error fields.
- Raw status blocks define `*_STS` fields for unmasked hardware state, including DSP status, clock/lock/error status, overclocked and underclocked subsystem status, short-circuit/shutdown status, IRQ pin state, ADSP2 IRQ0, AOD raw status, and jack debounce state.
- Always-on detection blocks define wake and trigger controls (`JD1`, `JD2`, `GP5`, `MICD_CLAMP`), IRQ1/IRQ2 rise/fall event bits, matching masks, raw status, and debounce bits.
- Audio processing controls include `FX_RATE` and `FX_STS`; EQ1-EQ4 controls and coefficient registers; DRC1/DRC2 signal detection, noise gate, quick-release, attack/decay, gain, compression, and knee fields; and LHPF1-LHPF4 mode/enable/coefficients.
- Converter and clock controls include ASRC enable/rate fields, ISRC1-ISRC3 high/low sample-rate and clock-select fields, ISRC interpolation/decimation/notch enable bits, clock latch/noise-gate set/clear controls, ANC source select, FCL/FCR ADC reformatter microphone mode fields, and DSP1 rate/enable/start/clock/status fields.
- Every field follows the local macro convention: a field value macro for single-bit fields where present, plus `_MASK`, `_SHIFT`, and `_WIDTH` forms used by regmap, ALSA SoC controls, DAPM widgets, and device-specific drivers.

## Control Flow

This chunk has no runtime control flow. It affects runtime behavior through code that includes `registers.h` and uses these constants to read or update hardware registers.

Typical consuming flow:

1. A codec, MFD, IRQ, or audio-control source includes `include/linux/mfd/arizona/registers.h`.
2. The source uses a register-address macro defined elsewhere in this same header, such as `ARIZONA_EQ1_1`, `ARIZONA_ASRC_ENABLE`, or an IRQ register address.
3. It combines that register address with a chunk-local field macro, commonly passing `_MASK`/`_SHIFT` values into regmap update helpers, ALSA `SOC_SINGLE*` controls, DAPM widgets, or IRQ-mask setup tables.
4. At runtime, those consumers program codec state: interrupt routing and masking, pad biasing, audio EQ/DRC/HPF blocks, ASRC/ISRC paths, clock gating, ANC source selection, ADC reformatter mode, or DSP1 lifecycle/status handling.

The `ARIZONA_V2_*` alternate-layout fields create a device-version branch in consumers: code must select the base or V2 bit positions according to the concrete Arizona-family device.

## State And Data Effects

- The chunk itself is immutable compile-time data and performs no reads or writes.
- Hardware state affected by consumers includes SLIMbus port status observation, IRQ polarity/output configuration, global IRQ1/IRQ2 masking, raw event status reads, AOD/jack-detect wake configuration, pad pull-up/pull-down behavior, audio signal processing parameters, sample-rate converter enables/rates, clock set/clear latches, and DSP1 enable/start/status bits.
- The IRQ status/mask/raw-status definitions are related but not interchangeable. `*_EINT1`/`*_EINT2` are latched interrupt status fields, `IM_*` fields are mask bits, and `*_STS` fields are raw status observations.
- The EQ and DRC blocks define parameter storage rather than algorithms. For EQ1-EQ4, register groups are repeated: control registers expose band gains and enables, while following 16-bit fields hold coefficients (`A`, `B`, `C`, `PG`) for bands. For DRC1/DRC2, ctrl1-ctrl5 fields expose detection thresholds, gate/compression behavior, gains, and knee points.
- The ISRC and ASRC fields gate data-path availability: enabling an interpolator/decimator or changing an FSH/FSL/rate/clock-select field can alter active audio routing, sample-rate conversion, and clock requirements.
- DSP1 fields control multiple staged resources: memory enable, system enable, core enable, start bit, clock source, RAM readiness, ping/pong buffer fullness, and active WDMA channels.

## Dependencies

- Register address macros for the fields in this chunk are mostly outside the requested lines, earlier in `sources/linux/include/linux/mfd/arizona/registers.h`. Examples include `ARIZONA_EQ1_1`, `ARIZONA_ASRC_ENABLE`, and DSP/IRQ register addresses used with these field masks.
- `sources/linux/drivers/mfd/arizona-irq.c` consumes IRQ polarity and the interrupt status/mask register definitions to configure and service Arizona-family interrupts.
- Codec drivers under `sources/linux/sound/soc/codecs/`, including `wm5102.c`, `wm5110.c`, `wm8997.c`, `wm8998.c`, and `cs47l24.c`, consume EQ, ASRC, DRC, HPF, clock, and related field shifts/masks in ALSA controls and DAPM widgets.
- Consumers depend on Linux regmap and ASoC helper APIs to apply these field constants safely. This header supplies bit layout only; it does not provide locking, volatile/register-cache policy, sequencing, or device-revision selection.
- Device-specific Arizona-family data determines which register blocks and alternate layouts are valid for a given chip. The chunk exposes common names across variants but does not encode per-device availability.

## Risks And Invariants

- The main invariant is exact hardware-map fidelity. A single wrong mask or shift can silently program the wrong bit in a codec register.
- `_MASK`, `_SHIFT`, and `_WIDTH` triples must stay internally consistent. For example, a 4-bit field shifted by 11 should have a mask covering bits 14:11; mismatches would break generic field-update helpers and ALSA controls.
- Single-bit field value macros and their `_MASK` forms are intentionally equal. Multi-bit fields often expose only `_MASK`, `_SHIFT`, and `_WIDTH`; code should not assume every field has a bare value macro.
- IRQ1, IRQ2, mask, and raw-status blocks look repetitive but are not always identical. Copying field sets across blocks can introduce false definitions, especially around DSP IRQ coverage and alternate-layout V2 fields.
- The alternate-layout comments say only moved fields are specified. Consumers must combine V2 macros with base-layout definitions carefully rather than treating V2 blocks as complete replacements.
- There are visible generated-comment issues that should not drive behavior: `ARIZONA_SPK_OVERHEAT_WARN_EINT1_MASK` has a comment spelling `SPK_OVERHEAD_WARN_EINT1`, `R3332 (0xD05)` labels an alternate layout while the preceding status-5 register is `0xD04`, and the `R3340 (0xD0C)` alternate-layout comment is repeated inside the IRQ2 mask section. Numeric macro values and names are the authoritative API in this header.
- Several comments describe bit ranges in ascending notation like `[4:6]` or `[2:3]` while masks and shifts imply the conventional high-to-low ranges. Tooling should validate against numeric masks, not only comment text.
- Because this range ends with the file `#endif`, it is the final chunk of the header, but it starts mid-register-family. The initial SLIMbus TX enable register heading and higher-numbered TX enable fields are unresolved in the previous chunk.

## Unresolved Cross-Chunk References

- The source range begins at `ARIZONA_SLIMTX4_ENA_WIDTH`, so the containing SLIMbus TX enable register heading and the definitions for `SLIMTX8` through part of `SLIMTX4` are outside this chunk.
- Register address macros paired with most field definitions are earlier in `registers.h`; this chunk alone cannot resolve numeric register addresses for field names such as `ARIZONA_EQ1_B1_GAIN_MASK` or `ARIZONA_DSP1_START`.
- Per-device selection of base vs `ARIZONA_V2_*` alternate layouts is implemented in driver code outside this chunk.
- Field value enumerations, legal value ranges beyond raw bit widths, reset defaults, volatile/cache policy, and required sequencing are not present here; they must be inferred from datasheets or consumer drivers.
- Earlier chunks likely define the include guard opening, the register-address namespace, and preceding audio/interrupt field groups. This chunk only confirms the closing `#endif`.

