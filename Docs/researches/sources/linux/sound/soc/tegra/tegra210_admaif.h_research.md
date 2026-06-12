# Research: sources/linux/sound/soc/tegra/tegra210_admaif.h

## Purpose
This header defines the register map, bit fields, default values, and core driver state for the Tegra ADMAIF ASoC driver. It covers Tegra210, Tegra186, and Tegra264 channel counts, base offsets, FIFO defaults, and stream-width limits.

## Important APIs/Data Structures
- Register layout constants: channel stride, RX/TX/global bases, last register values, and per-channel RX/TX register offsets.
- Bit field constants: FIFO packing enables, TX/RX enable bits, and soft-reset bits.
- Default register values: per-SoC CIF defaults and RX/TX FIFO control reset images for every supported ADMAIF channel.
- `enum DATA_8BIT`, `DATA_16BIT`, `DATA_32BIT`: internal packing-mode selector used by the C implementation.
- `enum ADMAIF_RX_PATH`, `ADMAIF_TX_PATH`, `ADMAIF_PATHS`: indexes conversion controls by stream path.
- `struct tegra_admaif_soc_data`: static SoC description consumed by probe and regmap callbacks.
- `struct tegra_admaif`: live component state used by DAI, control, regmap, and PCM callbacks.

## Control Flow
This file has no executable flow; it supplies constants and types used by `tegra210_admaif.c`. The C file builds regmap default tables from the FIFO/CIF defaults, computes channel register offsets from base/stride values, uses max-channel limits in DAI declarations, and stores probe-selected `tegra_admaif_soc_data` in `struct tegra_admaif`.

## Dependencies
- Assumes Linux bit macros such as `BIT()` are available through included kernel headers in the C file.
- The structure fields reference ALSA SoC types, DMAengine PCM DMA data, regmap, and Tegra isomgr state.
- The CIF default values are consumed together with `tegra_cif` programming helpers in the implementation.

## Integration Points
- Shared contract between the ADMAIF implementation and the rest of the Tegra audio stack.
- The channel counts and base offsets must match device-tree compatibles and hardware register maps.
- FIFO control defaults connect the ADMAIF channel numbering to the ADMA controller request/FIFO layout.
- `max_stream_ch` governs the DAI channel maximum and determines whether Tegra264 CIF helpers are required.

## Risks
- Incorrect FIFO default constants can silently route DMA data to the wrong FIFO or use wrong FIFO sizing.
- `TEGRA210_ADMAIF_MAX_CHANNEL` and `TEGRA186_ADMAIF_MAX_CHANNEL` are 16 even though Tegra186 has 20 ADMAIF channels; this distinction is intentional for stream width but easy to confuse with channel count.
- SoC-specific base offsets are used in generic register-access callbacks; a wrong offset can make valid registers unreadable/unwriteable through regmap.
- The arrays in `struct tegra_admaif` are dynamically sized by `num_ch`, so all control declarations in the C file must stay within that count.

## Test/Build Signals
- Build signals include successful compilation of macros expanded by the ADMAIF default tables and DAI/control arrays.
- Runtime validation should verify regmap access for RX, TX, and global registers on each supported SoC compatible.
- Audio tests should confirm all declared ADMAIF channels can open with the expected channel-count maximum and that FIFO packing works for S8/S16/S24/S32 formats.
