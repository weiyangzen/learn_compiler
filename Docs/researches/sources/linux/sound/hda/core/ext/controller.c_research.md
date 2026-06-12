# Research: sources/linux/sound/hda/core/ext/controller.c

## Purpose
This file implements HD-audio extended controller helpers for processing-pipe capability control, multilink discovery, multilink lookup, link power reference counting, stream-to-link routing, and codec link power integration.

## Important APIs/Data Structures
- `snd_hdac_ext_bus_ppcap_enable()` and `snd_hdac_ext_bus_ppcap_int_enable()` control processing-pipe enable and interrupts.
- `snd_hdac_ext_bus_get_ml_capabilities()` creates `struct hdac_ext_link` objects from ML capability registers.
- `snd_hdac_ext_link_free_all()` releases all discovered links.
- Lookup helpers find links by alternate link ID, codec address, or codec device name.
- `snd_hdac_ext_bus_link_power_up()`, `snd_hdac_ext_bus_link_power_down()`, and all-link variants toggle SPA and wait for CPA.
- `snd_hdac_ext_bus_link_get()` and `snd_hdac_ext_bus_link_put()` maintain per-link references and command-DMA state.
- `snd_hdac_ext_bus_link_power()` is the codec-facing link-power hook.

## Control Flow
ML discovery reads the link count from ML capability space, allocates one link object per link, records register base, capabilities, LSDIID codec-address mask, sublink count, optional alternate ID, initializes `ref_count` to one, and links it into `bus->hlink_list`. Link get increments the reference count under `bus->lock`; on a transition from zero to one, it restarts command DMA if needed, powers the link up, clears output stream mappings, waits for codec discovery, and updates codec mask. Link put decrements and, on a transition to zero, powers the link down and stops command DMA if all links are off.

## Dependencies
The file depends on HDA extended register definitions, base command-DMA helpers, bitfield helpers, allocation, and timing primitives. It requires `bus->mlcap` and/or `bus->ppcap` to have been discovered by base capability parsing before use.

## Integration Points
Extended bus users call capability discovery after base controller capability parsing. Extended stream users use link stream ID setters/clearers. Codec power changes can be routed through `snd_hdac_ext_bus_link_power()` by installing it as the bus link-power operation, tying codec runtime state to multilink power state.

## Risks
Several helpers log and return when `ppcap` is NULL; callers must check feature availability before relying on processing-pipe behavior. Reference counts start at one for discovered-on links, so initial power state assumptions must match hardware. Device-name parsing in `snd_hdac_ext_bus_get_hlink_by_name()` depends on names of the form `ehdaudio%dD%d`. Failed link power transitions return `-EIO` after bounded polling.

## Test/Build Signals
Runtime signals include discovered links matching ML capability count, successful link lookup by codec address/name, correct SPA/CPA transitions, command DMA stopping only when all links are idle, and codec mask updates after powering links. Build signals are exported extended-controller symbols resolving for ASoC/DSP users.
