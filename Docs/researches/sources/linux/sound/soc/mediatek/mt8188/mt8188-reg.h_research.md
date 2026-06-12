# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-reg.h

## Purpose

`mt8188-reg.h` is the MT8188 audio register map and bit-field definition header. It gives the MT8188 AFE, ASYS, ADDA, ETDM, DMIC, PCM, SPDIF, DPTX, GASRC, gain, interrupt, memory-interface, and interconnect blocks stable symbolic names for register offsets, masks, shifts, and common encoded values.

## Important APIs and Data Structures

- Register-offset macros cover top control/status (`AUDIO_TOP_CON*`, `AUDIO_TOP_STA*`), IRQ control/status, sine generator, SPDIF/IEC, ASYS, PCM, channel merge, multi-mic, ADDA/ADDA6, large AFE connection matrices, memif base/end/current pointers, ETDM, DMIC, gain, and GASRC blocks.
- `AFE_MAX_REGISTER` is defined as the highest listed register (`AFE_CONN183_6`), which can be used by regmap configuration as the valid address ceiling.
- Power and clock gate bit macros include `AUDIO_TOP_CON*_PDN_*`, ASYS timing bits, APLL tuner bits, and GASRC calibration clock select masks.
- Data-format masks describe PCM format, word length, master/slave mode, inversion, ETDM channel/word/bit length, sync, clock, AFIFO, relatch, and DPTX channel/width controls.
- ADDA/MTKAIF, DMIC, gain, and GASRC masks define fields used by lower-level DAI drivers to build `regmap_update_bits()` values without hard-coded numbers.

## Control Flow

This header has no executable control flow. Its definitions are consumed by C sources that sequence AFE initialization, clock gating, routing, stream start/stop, interrupt setup, and format programming. The implicit flow is register programming: a driver selects an offset macro, combines it with mask/value macros, and writes through regmap or raw MMIO helpers.

## Dependencies

The header assumes Linux bit macro definitions such as `BIT()` and `GENMASK()` are available through including translation units. It is MT8188-specific and is normally paired with MT8188 AFE common and DAI implementation files that know how to interpret each hardware block. The offsets also depend on the SoC hardware manual staying consistent with this table.

## Integration Points

The file is a shared contract between the MT8188 AFE platform driver, DAI implementations, machine-driver calibration paths, and any regmap setup that needs the maximum register. It provides the symbolic fields required for ADDA/MTKAIF protocol setup, ETDM routing, PCM interface setup, DMIC capture, DPTX output, GASRC calibration, gains, interrupts, and AFE connection matrix programming.

## Risks

Incorrect offsets or masks can misprogram unrelated audio hardware registers, which is high impact because most users are low-level clock, routing, or DMA paths. Several register families are generated in long numeric sequences, so copy/paste or off-by-one mistakes are plausible. Macros that encode values through shifts must match the corresponding masks or callers can leak bits into adjacent fields. Because this header has no type checking, register semantic errors usually appear only as runtime audio failures.

## Test and Build Signals

Build signals are successful compilation of MT8188 AFE and DAI sources that include this header, with no duplicate or missing macro names. Runtime signals include working regmap initialization using `AFE_MAX_REGISTER`, clean clock-gate and power transitions, correct PCM/ETDM/DMIC/DPTX formats, functional memif DMA pointer programming, expected interrupt status/clear behavior, and audio loopback or playback/capture paths that exercise ADDA, MTKAIF, and connection registers.
