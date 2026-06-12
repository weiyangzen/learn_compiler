# Research: sources/linux/sound/pcmcia/vx/vxpocket.c

## Purpose
This file is the PCMCIA bus driver and ALSA card creation layer for Digigram VXPocket V2 and VXPocket440 cards. It allocates ALSA/VX core state, requests PCMCIA I/O and IRQ resources, selects the correct hardware descriptor, loads firmware through the VX core, and handles suspend/resume and detach.

## Important APIs/Data Structures
- `vxp_cs_driver` is the `struct pcmcia_driver` registered through `module_pcmcia_driver()`.
- `vxpocket_hw` and `vxp440_hw` describe card names, VX types, codec/input/output counts, and output level scale.
- `snd_vxpocket_new()` creates the VX core with `snd_vxpocket_ops`, initializes PCMCIA resource fields, and attaches `link->priv`.
- `vxpocket_config()` requests I/O, registers the threaded VX IRQ handler pair, enables the PCMCIA device, and calls `snd_vxpocket_assign_resources()`.

## Control Flow
Probe finds a free module card index, honors the `enable[]` parameter, creates an ALSA card, allocates VXPocket state, stores the card allocation bit, and configures the PCMCIA device. Configuration inspects `prod_id[1]` to distinguish VXPocket from VXPocket440, requests I/O, requests a shared threaded IRQ, enables the device, and sets card names/resources before firmware setup. Detach marks the VX core stale, disconnects the ALSA card, releases IRQ/device resources, and frees the card when closed.

## Dependencies
The file depends on Linux PCMCIA core, ALSA card/module parameter APIs, generic VX core setup and IRQ handlers, and local operations/mixer support from `vxp_ops.c` and `vxp_mixer.c`.

## Integration Points
The module exposes PCMCIA IDs for manufacturer/card `0x01f1/0x0100`. Its resource assignment path calls `snd_vx_setup_firmware()`, which invokes the operation callbacks implemented in `vxp_ops.c`. ALSA users see a card named `Digigram VXPocket` or `Digigram VXPocket440`.

## Risks
Hardware type detection depends on `link->prod_id[1]`; unexpected CIS strings could select the wrong descriptor. Error unwinding must free IRQs only after successful requests. `card_alloc` is a shared bitset without explicit locking, which relies on PCMCIA probe serialization. Suspend/resume delegates to VX core only when the card remains present.

## Test/Build Signals
Build requires `CONFIG_SND_VXPOCKET`, PCMCIA, and generic VX core. Runtime signals include module load, PCMCIA probe, firmware setup success, valid ALSA card registration, IRQ activity, clean card removal while streams are open, and resume restoring audio after a present-card suspend.
