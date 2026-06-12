# Research: sources/linux/include/sound/hda_chmap.h

## Purpose
This header defines HDA HDMI/DisplayPort channel-map support for multichannel audio. It models CEA speaker allocations, channel-map operations, active channel calculation, slot mapping, and ALSA chmap control creation.

## Important APIs/Data Structures
`struct hdac_cea_channel_speaker_allocation` stores CEA channel allocation index, up to eight speakers, and derived channel count/speaker mask. `struct hdac_chmap_ops` provides overridable callbacks for allocation validation, TLV chmap generation, user chmap validation, speaker allocation lookup, get/set channel maps, PCM attachment checks, HDMI ASP slot get/set, and converter channel count. `struct hdac_chmap` stores maximum channels, ops, and `hdac_device`. Exported helpers register ops, choose channel allocation, get active channels, set up channel mapping, print allocation text, map CA to allocation, translate chmap/speaker masks, and add ALSA chmap controls.

## Control Flow
Runtime flow is: register chmap ops for an HDA device, add PCM chmap controls, validate requested user maps against CEA allocations and device-specific ops, compute active channels for a channel allocation, program HDMI ASP slot-to-channel mapping and converter channel count, then report or print the resulting allocation.

## Dependencies
The header includes `<sound/pcm.h>` and `<sound/hdaudio.h>`. It depends on HDA core types, ALSA PCM/chmap control infrastructure, and HDMI/CEA speaker allocation semantics.

## Integration Points
HDA HDMI codec drivers include this header to expose channel-map controls and program HDMI audio sample packet slots. Device-specific operations allow codecs with non-standard mapping requirements to override default behavior.

## Risks
Incorrect channel allocation or slot mapping can swap speakers, drop channels, or advertise unsupported layouts to user space. Callback implementations must validate user-provided maps carefully, especially when PCM attachment or non-PCM streams change allowable mappings.

## Test/Build Signals
Build signal is successful HDA HDMI codec compilation. Runtime signals include ALSA chmap controls appearing, valid layouts accepted and invalid ones rejected, correct channel count for selected CA values, speaker allocation text fitting the advised buffer size, and audible channel order matching HDMI receiver expectations.
