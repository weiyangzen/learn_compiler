# Research: sources/linux/sound/soc/tegra/tegra_cif.h

## Purpose
This header provides common inline helpers for programming Tegra Audio Client Interface (CIF) control registers. CIF registers describe FIFO thresholds, audio/client channel counts, bit widths, and conversion behavior between audio clients.

## Important APIs/data structures
`struct tegra_cif_conf` stores threshold, audio/client channels, audio/client bit widths, expansion, stereo conversion, replication, truncation, and mono conversion fields. `tegra_set_cif()` writes the standard field layout. `tegra264_set_cif()` handles the Tegra264 field layout, where audio bits and channel shifts differ. Bit definitions include `TEGRA_ACIF_BITS_8`, `16`, `24`, `32`, and `TEGRA_ACIF_UPDATE_MASK`.

## Control flow
Both inline functions build a packed 32-bit CIF value from the configuration structure, subtract one from channel counts to match hardware encoding, and call `regmap_update_bits()` with the common update mask. There is no branching except the separate function selection by caller.

## Dependencies
The file depends only on `linux/regmap.h`. Callers are responsible for supplying a live regmap, a valid CIF register offset, and sanitized channel/bit values.

## Integration points
Modern Tegra audio component drivers can include this helper to avoid open-coded CIF packing. It complements older AHUB-specific CIF helpers used by Tegra30-era code. Machine and DAI drivers call the helper during `hw_params()` when converting ALSA PCM parameters to hardware CIF configuration.

## Risks
Channel values are encoded as `count - 1`, so zero channel counts underflow. The update mask excludes reserved bits but assumes the target hardware uses the same write mask. Tegra264 has a distinct layout; using the wrong helper would program channels and sample width incorrectly.

## Test/build signals
Compilation validates inline syntax in each including driver. Runtime validation comes from successful audio path setup with matching channel count and sample width. Tests should inspect register writes for standard Tegra and Tegra264 layouts and cover mono, stereo, multichannel, and 16/24/32-bit configurations.
