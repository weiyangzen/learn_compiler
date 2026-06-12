# Research: sources/linux/sound/usb/6fire/chip.c

## Purpose
Owns TerraTec DMX 6Fire USB module registration, USB probe/disconnect, ALSA card creation, and lifetime coordination across the driver's subcomponents.

## Important APIs/data structures
Defines module parameters `index`, `id`, and `enable`, the global `chips[SNDRV_CARDS]`, USB `device_table`, and `usb_driver`. Operates on `struct sfire_chip` from `chip.h`.

## Control flow
Probe serializes on `register_mutex`, reuses an existing chip for additional interfaces, runs firmware initialization, creates an ALSA card, initializes comm, MIDI, PCM, then controls, and registers the card. Disconnect decrements interface count, marks shutdown, disconnects ALSA, aborts subcomponents, and frees the card when closed.

## Dependencies
Depends on local `firmware`, `pcm`, `control`, `comm`, and `midi` modules plus ALSA card and USB core APIs.

## Integration points
This is the root integration point for all 6fire files. `card->private_free` calls subcomponent destroy functions; subcomponent aborts are ordered before `snd_card_free_when_closed`.

## Risks
Firmware upload returns `FW_NOT_READY` and intentionally defers ALSA registration, so callers must handle a probe with no interface data. Multiple interfaces share one chip via `intf_count`. After `snd_card_free_when_closed`, embedded chip memory must not be touched.

## Test/build signals
Signals include module binding to USB ID `0x0ccd:0x0080`, correct firmware gate behavior, successful ALSA card registration, and clean disconnect with no URB or card lifetime warnings.
