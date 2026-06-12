# Research: sources/linux/sound/soc/tegra/tegra30_i2s.h

## Purpose
This header defines the Tegra30 I2S register map, bit fields, and per-device state used by the Tegra30/Tegra124 I2S ASoC driver.

## Important APIs/data structures
The file defines register offsets such as `TEGRA30_I2S_CTRL`, `TEGRA30_I2S_TIMING`, CIF control registers, flow counters, and coefficient registers. It also defines field encodings for transfer enable bits, master mode, frame format, LRCK polarity, sample container size, channel bit count, data offsets, TDM slots, and flow status. `struct tegra30_i2s_soc_data` contains a SoC-specific `set_audio_cif()` callback. `struct tegra30_i2s` stores DAI, clock, regmap, AHUB CIF/FIFO identifiers, DMA channel names, DMA data, and PCM config.

## Control flow
The header itself has no runtime control flow. Its constants drive the implementation in `tegra30_i2s.c`: probe fills `struct tegra30_i2s`, `set_fmt()` writes `CTRL` fields, `hw_params()` writes `TIMING`, `OFFSET`, and CIF registers, TDM setup writes `SLOT_CTRL` and `CH_CTRL`, and trigger paths update transfer bits.

## Dependencies
It includes `tegra_pcm.h` for DMA/PCM declarations and expects `struct regmap` and `struct tegra30_ahub_cif_conf` to be visible through the includer stack. It is tightly coupled to Tegra AHUB enum types used for FIFO and CIF routing.

## Integration points
The bit definitions form the contract between the Linux ASoC driver and the Tegra30-family I2S hardware. The data structure is shared only within the Tegra I2S implementation, but it carries objects consumed by ASoC DAI registration, dmaengine PCM, and AHUB FIFO allocation.

## Risks
The register definitions are hardware ABI: off-by-one shifts, masks, or wrong channel directions would corrupt audio programming. Slot and channel count fields are small, so callers must validate values before shifting. The structure embeds fixed eight-byte DMA channel-name buffers, so AHUB allocation helpers must respect the provided buffer length.

## Test/build signals
Compilation of `tegra30_i2s.c` validates symbol and type compatibility. Runtime validation is indirect through successful register programming, DAI probe, PCM open, and audio transfer. Hardware tests should confirm LRCK/FSYNC format, timing bit counts, TDM slot masks, and flow counter behavior.
