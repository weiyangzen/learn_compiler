# Research: sources/linux/sound/soc/fsl/pcm030-audio-fabric.c

## Purpose
`pcm030-audio-fabric.c` is the Phytec PCM030 board fabric driver for MPC5200 PSC AC97 audio. It connects the PSC AC97 analog and IEC958 DAIs to a WM9712 codec and registers a fixed ASoC card.

## Important APIs/Data Structures
- `struct pcm030_audio_data` stores the registered card and the allocated codec platform device.
- `pcm030_fabric_dai[]` defines two links: `"AC97.0"` analog to `"wm9712-hifi"` and `"AC97.1"` IEC958 to `"wm9712-aux"`.
- `pcm030_card` is a static `snd_soc_card` named `"pcm030"`.
- `pcm030_fabric_probe()` validates board compatibility, sets platform OF nodes, loads/creates the codec, and registers the card.

## Control Flow
Probe first checks `of_machine_is_compatible("phytec,pcm030")`. It allocates private data, sets `card->dev`, parses the `asoc-platform` phandle, assigns that platform node to each prelink, requests the WM9712 module, allocates and adds a `"wm9712-codec"` platform device, registers the card, and stores driver data. Remove unregisters the card and codec platform device.

## Dependencies
- Depends on MPC5200 AC97 CPU DAI names, WM9712 codec module/device names, OF, and ASoC core.
- Matches compatible `"phytec,pcm030-audio-fabric"` but additionally requires machine compatible `"phytec,pcm030"`.

## Integration Points
- Consumes DAIs exported by `mpc5200_psc_ac97.c`.
- Supplies the board-level card tying PSC AC97 to WM9712 analog and auxiliary paths.

## Risks
- Static card/link data can be problematic for multiple instances.
- If `platform_device_alloc()` fails, code logs but still attempts to add the device pointer.
- The parsed `platform_np` reference is not released.
- Error handling after codec device creation must unregister it on card registration failure.

## Test/Build Signals
- Build requires MPC5200 AC97 and WM9712 codec support.
- Runtime signals include module autoload of `snd-soc-wm9712`, codec platform device creation, and a registered `"pcm030"` card with two AC97 links.
- Tests should cover missing `asoc-platform`, codec module/device failure, and remove cleanup.
