# Research: sources/linux/sound/soc/loongson/loongson_card.c

## Purpose

This file implements a generic Loongson ASoC machine driver that connects a Loongson I2S CPU DAI to a codec discovered through ACPI or device tree and configures shared master-clock rates.

## Important APIs and Data Structures

- `struct loongson_card_data` embeds `snd_soc_card` and stores `mclk_fs`.
- `loongson_dai_links[]` defines a single I2S link named `Loongson Audio Port`.
- `loongson_card_hw_params()` programs CPU and codec sysclk to `mclk_fs * sample_rate`.
- ACPI and OF parsing helpers fill CPU, platform, codec, and codec DAI references.

## Control Flow

Probe allocates card data, reads `model` and `mclk-fs`, chooses ACPI or OF parsing, sets DAI link endpoints, and registers the card. ACPI parsing resolves `cpu` and `codec` references and builds an I2C codec name. OF parsing reads `cpu` and `codec` child nodes and uses `snd_soc_of_get_dlc()`.

## Dependencies

The driver depends on ASoC card APIs, firmware properties, ACPI or OF nodes, the `loongson-i2s` CPU DAI, and a codec DAI name supplied by firmware.

## Integration Points

It binds to `loongson,ls-audio-card` for DT and also supports ACPI companion data. It pairs with either the PCI or platform Loongson I2S controller driver.

## Risks

`mclk-fs` is required by probe even though `hw_params` tolerates zero. ACPI codec naming assumes an I2C physical device name. Static global `codec_name` and static DAI link mutation make concurrent multiple cards risky.

## Test and Build Signals

Runtime signals include successful card registration with firmware-provided model, valid CPU/platform/codec link resolution, and sysclk programming on stream setup.
