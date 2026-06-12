# Research: sources/linux/sound/soc/fsl/efika-audio-fabric.c

## Purpose
This file is a legacy machine/fabric driver for the bplan Efika MPC52xx platform using PSC AC97 interfaces and the STAC9766 codec. It creates an ASoC card with separate analog and IEC958 AC97 links.

## Important APIs and Data Structures
Two `SND_SOC_DAILINK_DEFS` blocks define analog and IEC958 links. The CPU DAIs are `mpc5200-psc-ac97.0` and `.1`, the codec is `stac9766-codec` with analog or IEC958 DAI names, and the platform is `mpc5200-pcm-audio`.

`efika_fabric_dai[]` contains two `snd_soc_dai_link` entries. `card` is the `snd_soc_card` named `Efika`, with those two links.

## Control Flow
The module init function first checks `of_machine_is_compatible("bplan,efika")`. If not running on Efika, it returns `-ENODEV`. Otherwise it allocates a `soc-audio` platform device, stores the card as driver data, and adds the platform device. Errors release the allocated device.

There is no explicit module exit path in this file.

## Dependencies
The driver depends on platform device registration, OF machine compatibility, ASoC core, and the MPC5200 AC97/PCM plus STAC9766 codec drivers selected by Kconfig. It includes `mpc5200_dma.h` for the MPC5200 audio platform context.

## Integration Points
Kconfig symbol `SND_MPC52xx_SOC_EFIKA` and the FSL Makefile build this file. It integrates with the legacy `soc-audio` platform driver by registering a platform device rather than using a normal platform_driver probe. The ASoC card links bind to named CPU, codec, and platform components.

## Risks
The hard-coded component names must match the registered MPC5200 AC97/PCM and STAC9766 devices. Since the module init creates a platform device only on a machine-compatible check, DT/platform naming changes can prevent registration. The absence of a matching cleanup path means this is shaped for legacy machine-driver lifetime assumptions.

## Test and Build Signals
Build requires `SND_MPC52xx_SOC_EFIKA` and its selected MPC5200 AC97/STAC9766 dependencies. Runtime success is indicated by the `soc-audio` platform device registering on `bplan,efika`, the `Efika` card appearing, and both `AC97 Analog` and `AC97 IEC958` links binding.
