# Research: sources/linux/include/linux/mfd/wm8994/registers.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0a691200b956_0001: lines 1-4379
- chunk_327c7b8289a2_0002: lines 4380-4817

## Synthesized Findings

### chunk_0a691200b956_0001 lines 1-4379

# Chunk Research: chunk_0a691200b956_0001

Source path: `sources/linux/include/linux/mfd/wm8994/registers.h`
Line range: 1-4379

## Scope

This chunk contains the start of the WM8994 MFD register-definition header: license/header comments, include guard, the complete register-address macro list, register-count/cache boundary macros, and most of the field-definition macro section through the end of `R1825 (0x721) - Pull Control (2)`. The chunk ends immediately before `R1840 (0x730) - Interrupt Status 1`, so interrupt field definitions and the header footer are outside this range.

The file is declarative C preprocessor API, not executable logic. It exposes numeric register addresses and bitfield metadata for WM8994-family audio codecs and related variants such as WM8958 and WM1811.

## APIs And Macro Surface

- Header guard API:
  - `__MFD_WM8994_REGISTERS_H__` protects the declarations in this header. The matching `#endif` is not visible in this chunk because it occurs after line 4379.
- Register-address macros:
  - `WM8994_*`, `WM8958_*`, and `WM1811_*` macros map symbolic register names to numeric register addresses. The visible address map spans low analogue/audio power registers (`0x00` through `0x60`), mic detect (`0xD0`-`0xD2`), chip/control/write-sequencer control (`0x100`-`0x111`), clock/FLL/audio-interface blocks (`0x200`-`0x323`), digital volume/filter/DRC/EQ/routing blocks (`0x400`-`0x621`), GPIO/pull/interrupt-related register addresses (`0x700`-`0x748`), WM8958 DSP and firmware metadata/register blocks (`0x900`-`0x260B`), and the full write sequencer address run `WM8994_WRITE_SEQUENCER_0` through `_511` at `0x3000`-`0x31FF`.
  - `WM8994_REGISTER_COUNT` is `736`, `WM8994_MAX_REGISTER` is `0x31FF`, and `WM8994_MAX_CACHED_REGISTER` is `0x749`.
- Field-definition macros:
  - Each visible field generally provides a value macro for single-bit fields plus `_MASK`, `_SHIFT`, and `_WIDTH` companions. Multi-bit fields usually provide `_MASK`, `_SHIFT`, and `_WIDTH` without a direct value macro.
  - The field section covers software reset; power management; analogue input, output, speaker, line, anti-pop, MICBIAS, LDO, charge-pump, class-W, DC-servo, analogue headphone, mic-detect, chip revision, control interface, write-sequencer control, AIF clocking/rates, FLL1/FLL2, AIF1/AIF2/AIF3 serial interface control, digital volumes, ADC/DAC filters, noise gates, DRC, EQ coefficients, digital mixer routing, DAC output volume/softmute, oversampling, sidetone, WM1811 jack-detect control, and pull-control fields.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessing control flow is the include guard:

1. `#ifndef __MFD_WM8994_REGISTERS_H__`
2. `#define __MFD_WM8994_REGISTERS_H__`
3. The macro body visible in this chunk.

Consumers provide all runtime behavior by including the header and using these constants with register-map, MFD, regulator, IRQ, GPIO, ASoC codec, or platform-driver logic elsewhere.

## State And Data Ownership

- The chunk declares no variables, structures, functions, allocations, locks, or ownership-bearing objects.
- Hardware state is represented indirectly by constant addresses and field masks. Any actual state lives in device registers and in external driver data structures that use these macros.
- The macro names encode a shared ABI contract between Linux drivers and the WM8994-family register map. For example, `*_MASK`, `*_SHIFT`, and `*_WIDTH` constants are intended to be combined with bitfield helpers or manual masking/shifting in caller code.

## Dependencies

- This header has no `#include` directives in the visible range. It depends only on the C preprocessor and integer literal syntax.
- Downstream dependencies are external to this chunk:
  - Linux MFD and ASoC WM8994 drivers include these names to read, write, cache, and update codec registers.
  - Regmap-style code depends on `WM8994_MAX_REGISTER`, `WM8994_MAX_CACHED_REGISTER`, and register address constants to size and validate register cache/IO operations.
  - Bitfield users depend on the `_MASK`, `_SHIFT`, and `_WIDTH` naming convention staying consistent.
  - Variant-specific users must distinguish `WM8994_`, `WM8958_`, and `WM1811_` symbols because not all registers or fields apply to every chip.

## Register Families Visible In This Chunk

- Analogue and power blocks:
  - Software reset, power management 1-6, input mixers, line input volumes, output volumes, speaker mixer/Class-D controls, speaker volume, output mixers, HPOUT2, line mixers, additional control, anti-pop, MICBIAS, LDO, charge pump, class-W, DC servo, analogue headphone, and mic-detect fields.
- Clocking and digital interfaces:
  - AIF1/AIF2 clocking, global clocking, AIF rates, rate status, FLL1/FLL2 controls, WM8958 EFS fields, AIF1/AIF2/AIF3 format/word-length/clock polarity/master-slave/data-inversion fields, and AIF LRCLK/BCLK dividers.
- Digital processing and routing:
  - AIF1/AIF2 ADC/DAC volumes, ADC high-pass filter controls, DAC mute/de-emphasis/3D controls, WM8958 noise gates, DRC controls, EQ gains and 16-bit EQ coefficient registers, DAC mixer volumes/routing, AIF1 ADC mixer routing, DAC output volumes, softmute, oversampling, and sidetone.
- GPIO, pull, interrupt address map:
  - The address list includes GPIO registers 1-11, pull controls 1-2, interrupt status/mask/control, and IRQ debounce. The field-definition part of this chunk reaches only jack-detect and pull-control fields; interrupt status field definitions begin after this chunk.
- WM8958 DSP/firmware/register blocks:
  - Address macros cover DSP2 program/config/version/test/configuration registers, firmware build/id/version registers, MBC cutoff/filter/coefficient registers, and RMS limit registers. Their field definitions are mostly outside the visible line range.
- Write sequencer:
  - The address list includes `WM8994_WRITE_SEQUENCER_0` through `WM8994_WRITE_SEQUENCER_511`, a dense sequence from `0x3000` through `0x31FF`.

## Risks And Edge Cases

- This header is a hardware ABI surface. A wrong literal, mask, shift, or width can silently misprogram real codec hardware. The risk is high even though the code has no executable branches.
- Some symbol names are intentionally shared across multiple registers. Examples include volume update bits such as `WM8994_AIF1ADC1_VU` on left/right volume registers and repeated `WM8958_AIF1_LRCLK_INV` definitions for AIF1 ADC and DAC LRCLK registers. These duplicate macro definitions are legal only because the replacement values match; changing one occurrence without the others would produce compiler redefinition warnings or inconsistent ABI documentation.
- Variant-specific macros are intermixed. Callers must not assume a `WM8958_` or `WM1811_` field is valid on plain WM8994 hardware solely because it appears in this common header.
- Register address coverage is sparse in places. `WM8994_MAX_REGISTER` covers the high write-sequencer range, while `WM8994_MAX_CACHED_REGISTER` stops at `0x749`; callers must use the cache boundary rather than assuming all addresses up to the maximum register are cacheable.
- The chunk boundary splits the field-definition section. The visible range finishes `R1825 (0x721) - Pull Control (2)` but does not include subsequent interrupt field definitions, DSP fields, or the final include-guard close.
- Macro-only headers are hard to validate with local unit tests. Correctness depends on cross-checking against the codec datasheet and existing driver behavior.

## Unresolved Cross-Chunk References

- Lines after 4379 define the field macros for interrupt status/raw/mask/control, IRQ debounce, DSP2 program/config/version fields, and the closing `#endif`.
- Drivers that consume this header are outside this chunk; they determine how these constants are applied to regmap reads/writes, cache policy, interrupt handling, power sequencing, DAPM routing, and codec controls.
- The source of truth for the register map is not visible here. Any whole-file assessment should compare this generated-style header with the relevant WM8994/WM8958/WM1811 datasheet tables and with sibling WM8994 driver files.


### chunk_327c7b8289a2_0002 lines 4380-4817

# Chunk Research: chunk_327c7b8289a2_0002

Source path: `sources/linux/include/linux/mfd/wm8994/registers.h`
Line range: 4380-4817

## Scope

This chunk is the final register-field definition slice of `registers.h`. It begins with the trailing `SPKMODE_PU` pull-control shift/width macros from `R1825 (0x721) - Pull Control (2)`, then defines WM8994 interrupt status, raw status, mask, global interrupt mask, and debounce bitfields. The last portion switches to WM8958-specific DSP2 and MBC field macros, then closes the header guard with `#endif`.

The file contains no functions, structs, enums, or executable code in this range. Its API surface is a set of C preprocessor constants consumed by MFD interrupt handling and ASoC codec/DSP control code.

## APIs And Data

- `WM8994_SPKMODE_PU_SHIFT` and `WM8994_SPKMODE_PU_WIDTH` complete the `SPKMODE_PU` field definition from the preceding chunk; the value and mask macros are outside this line range.
- `R1840 (0x730) - Interrupt Status 1` defines latched GPIO interrupt bits `WM8994_GP1_EINT` through `WM8994_GP11_EINT`, with matching `_MASK`, `_SHIFT`, and `_WIDTH` forms. GPIO bits occupy positions 0-10.
- `R1841 (0x731) - Interrupt Status 2` defines latched non-GPIO interrupt bits for thermal shutdown/warning, microphone detect/short, FLL lock, SRC lock, DRC signal detect, FIFO error, write-sequencer done, and DC servo done. Each bit has value, mask, shift, and width macros.
- `R1842 (0x732) - Interrupt Raw Status 2` mirrors the status-2 events as raw status macros using `_STS` names instead of `_EINT`, without a visible raw-status-1 GPIO register in this chunk.
- `R1848 (0x738) - Interrupt Status 1 Mask` mirrors the GPIO interrupt bits using `WM8994_IM_GP*_EINT` macros for masking individual GPIO interrupt sources.
- `R1849 (0x739) - Interrupt Status 2 Mask` mirrors the status-2 interrupt bits using `WM8994_IM_*_EINT` macros for masking non-GPIO sources.
- `R1856 (0x740) - Interrupt Control` defines `WM8994_IM_IRQ` as bit 0, the top-level interrupt mask/control bit.
- `R1864 (0x748) - IRQ Debounce` defines debounce enable bits for thermal warning/shutdown and microphone detect/short events.
- `R2304 (0x900) - DSP2_Program` defines `WM8958_DSP2_ENA`, the DSP2 program-enable bit.
- `R2305 (0x901) - DSP2_Config` defines `WM8958_MBC_SEL` as a two-bit field in bits 5:4 and `WM8958_MBC_ENA` as bit 0.
- `R2560` through `R2565` define full-width and split-field DSP2 metadata registers for magic number, release date/time, major/minor version, and build version.
- `R2573 (0xA0D) - DSP2_ExecControl` defines DSP2 run/stop command bits: `WM8958_DSP2_RUN`, `RUNR`, `STOP`, `STOPI`, `STOPS`, and `STOPC`.

## Control Flow

There is no local control flow because this is a macro-only header chunk. Runtime behavior emerges in consumers that include this header:

- Interrupt control code can read status registers, mask with the `_EINT` constants, acknowledge by writing status bits, and configure masks using the matching `IM_*` definitions.
- Raw status consumers can inspect the `_STS` definitions for level/current-event state independent of the latched status-2 register.
- Debounce consumers can update `R1864` with `*_DB` bits to filter selected thermal and microphone events.
- DSP2 control consumers enable DSP2 with `WM8958_DSP2_ENA`, select an MBC path with `WM8958_MBC_SEL_SHIFT` and `WM8958_MBC_SEL_MASK`, enable MBC processing with `WM8958_MBC_ENA`, and command DSP execution through `WM8958_DSP2_EXECCONTROL` bits such as `WM8958_DSP2_RUNR` and `WM8958_DSP2_STOP`.

## State And Data Effects

- The macros themselves have no state and no side effects.
- When used with regmap or ASoC register helpers, these constants target 16-bit codec register fields. Most fields in this chunk are single-bit flags, with `WM8958_MBC_SEL` as a two-bit selector and several DSP2 version/date registers exposing 8-bit or 16-bit fields.
- Interrupt state represented here is split into latched status (`*_EINT`), raw status (`*_STS` for status register 2 only in this chunk), individual interrupt masks (`IM_*`), top-level IRQ masking (`IM_IRQ`), and debounce enables (`*_DB`).
- DSP state represented here includes program enable, MBC routing/enable, firmware metadata, and execution command bits; the actual DSP firmware/configuration memory ranges continue outside this chunk via register-address macros and later field definitions elsewhere in the file.

## Dependencies

- This chunk depends on earlier register-address macros in the same header, including `WM8994_INTERRUPT_STATUS_1`, `WM8994_INTERRUPT_STATUS_2`, `WM8994_INTERRUPT_RAW_STATUS_2`, `WM8994_INTERRUPT_STATUS_1_MASK`, `WM8994_INTERRUPT_STATUS_2_MASK`, `WM8994_INTERRUPT_CONTROL`, `WM8994_IRQ_DEBOUNCE`, `WM8958_DSP2_PROGRAM`, `WM8958_DSP2_CONFIG`, and `WM8958_DSP2_EXECCONTROL`.
- `sources/linux/drivers/mfd/wm8994-irq.c` consumes the interrupt status macros in its `regmap_irq` table. The visible table maps status-2 events with `.reg_offset = 1` and GPIO events to status register 1 masks, then configures `status_base`, `mask_base`, and `ack_base` from register-address macros outside this chunk.
- `sources/linux/sound/soc/codecs/wm8958-dsp2.c` consumes the DSP2 and MBC macros when loading firmware, enabling DSP2, selecting the active path, running the DSP with `WM8958_DSP2_RUNR`, disabling MBC with `WM8958_MBC_ENA`, stopping with `WM8958_DSP2_STOP`, and clearing `WM8958_DSP2_ENA`.
- The macros assume the codec register access layer preserves unrelated bits by using masks with update helpers such as `snd_soc_component_update_bits()` or equivalent regmap operations.
- Naming and bit layout are generated-style and align with the rest of `registers.h`; consumers rely on the consistent value/mask/shift/width quartet pattern.

## Risks And Invariants

- The interrupt status, mask, and debounce definitions must remain bit-for-bit aligned with the hardware datasheet and with `wm8994-irq.c`'s regmap register offsets. A wrong bit value can route, mask, or acknowledge the wrong interrupt source.
- `R1840` and `R1848` define GPIO bits 1-11 in bit positions 0-10. Any consumer constructing GPIO numbers must account for the off-by-one naming convention between GPIO labels and bit positions.
- In `wm8994-irq.c`, the visible table entry for `WM8994_IRQ_GPIO(9)` uses `WM8994_GP8_EINT`; this chunk defines a distinct `WM8994_GP9_EINT` at bit 8. That mismatch is outside this header chunk but is a visible consumer risk for merged analysis.
- Raw status macros are present only for interrupt status 2 in this line range. Consumers needing raw GPIO status must be resolved in adjacent chunks or hardware documentation.
- The top-level `WM8994_IM_IRQ` mask is only one bit. Confusing it with per-source `WM8994_IM_*_EINT` masks would disable or enable broader interrupt delivery than intended.
- DSP2 execution bits are command/status-looking names packed into one register. Consumers should use the documented run/stop command bits rather than treating all bits as stable state flags.
- `WM8958_MBC_SEL` is a two-bit field at bits 5:4. Callers must shift path values with `WM8958_MBC_SEL_SHIFT` and mask them with `WM8958_MBC_SEL_MASK` to avoid corrupting adjacent config bits.
- This chunk ends with the header guard close. Any attempt to add further macros after line 4817 would place them outside the guard unless the surrounding file structure is changed.

## Unresolved Cross-Chunk References

- The opening `SPKMODE_PU` value and mask macros are in the preceding line range; this chunk only contains its shift and width.
- Register address definitions for all commented registers are earlier in `registers.h`; this chunk provides fields but not the symbolic register addresses.
- The full interrupt number enumeration, IRQ domain setup, and all interrupt consumers are outside this chunk. Only a partial consumer relationship is visible through `wm8994-irq.c`.
- Raw status register 1, if present, is outside this range; only raw status 2 field definitions are visible here.
- DSP2 firmware memory/register definitions beyond `R2573`, including many `WM8958_DSP2_*` addresses listed earlier in the header, are outside this range.
- Hardware semantics such as write-one-to-clear behavior, debounce timing, and exact DSP2 command sequencing are not encoded in the macros and must be resolved from drivers or datasheet-backed chunks.

