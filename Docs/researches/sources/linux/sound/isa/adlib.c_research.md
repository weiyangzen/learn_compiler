# Research: sources/linux/sound/isa/adlib.c

## Purpose
This file implements a minimal legacy ISA driver for AdLib-compatible FM synthesis cards. It exposes an ALSA card containing an OPL2/OPL3 hwdep device without PCM or mixer support.

## Important APIs and Data Structures
The driver uses module parameter arrays for card index, ID, enable, and FM port. Its key APIs are `snd_devm_card_new()`, `devm_request_region()`, `snd_opl3_create()`, `snd_opl3_hwdep_new()`, and `snd_card_register()`. `struct isa_driver snd_adlib_driver` supplies match and probe callbacks.

## Control Flow
`snd_adlib_match()` requires an enabled slot and explicit port. `snd_adlib_probe()` creates a managed ALSA card, claims four I/O ports, fills card identity strings, creates the OPL device at `port` and `port + 2`, creates the FM hwdep interface, registers the card, and stores the card as ISA drvdata.

## Dependencies
The file depends on Linux ISA driver support, managed I/O region allocation, ALSA core card creation, and `sound/opl3.h`. It has no PnP, DMA, IRQ, PCM, or mixer dependency.

## Integration Points
The only user-facing ALSA functionality is the OPL hwdep device. The claimed I/O region is stored in `card->private_data` so the managed card lifetime holds the region.

## Risks
There is no port autoprobe; a user must provide the correct base port. The driver claims only four I/O ports and passes `OPL3_HW_AUTO`, so failed OPL detection aborts probe. Because there are no PM callbacks, power-management behavior is limited to generic device/card teardown.

## Test and Build Signals
Build success requires OPL3 helper symbols. Runtime validation is a successful claim of the configured port range, successful OPL creation, `snd_opl3_hwdep_new()` success, and card registration with a long name like `AdLib FM at 0x388`.
