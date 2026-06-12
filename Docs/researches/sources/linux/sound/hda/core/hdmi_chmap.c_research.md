# Research: sources/linux/sound/hda/core/hdmi_chmap.c

## Purpose
`hdmi_chmap.c` implements HDMI/DisplayPort channel allocation and ALSA channel-map controls for the HD-audio core. It translates ELD speaker allocation bits, CEA channel allocation indices, and ALSA `SNDRV_CHMAP_*` positions into codec pin slot programming.

## Important APIs/Data Structures
Key exported APIs include `snd_hdac_register_chmap_ops()`, `snd_hdac_add_chmap_ctls()`, `snd_hdac_channel_allocation()`, `snd_hdac_setup_channel_mapping()`, `snd_hdac_get_active_channels()`, `snd_hdac_chmap_to_spk_mask()`, and `snd_hdac_spk_to_chmap()`. The main tables are `channel_allocations[]`, `hdmi_channel_mapping[][]`, `eld_speaker_allocation_bits[]`, and `map_tables[]`. The `hdac_chmap_ops` callback set provides pin-slot I/O, CEA validation, TLV conversion, and converter channel-count programming.

## Control Flow
Registration installs default chmap ops and initializes derived channel counts and speaker masks. Allocation either derives a CEA CA from ELD speaker bits or validates a user-supplied ALSA channel map. Setup then programs each HDMI ASP slot through `AC_VERB_SET_HDMI_CHAN_SLOT`, using manual assignments for user maps or default CEA mappings otherwise. ALSA control callbacks expose channel-map info/get/put and generate TLV channel-map capability containers filtered by monitor speaker allocation.

## Dependencies
The file depends on ALSA controls/TLV, `sound/hda_chmap.h`, HDA codec verb helpers, and HDMI/CEA constants. It calls into caller-provided `hdac_chmap_ops` hooks for per-pin state, speaker allocation, validation, attachment, and map storage.

## Integration Points
HDMI codec drivers register these ops on an `hdac_device` and call the allocation/setup helpers while preparing PCM streams. `snd_pcm_add_chmap_ctls()` creates the base ALSA controls that this file overrides with HDMI-specific handlers.

## Risks
Channel allocation is table-order sensitive and the source itself notes that multiple possible CA matches can choose the wrong one. Manual maps are constrained to known speaker positions and can fail with `-EINVAL`. Runtime state checks reject channel-map changes while streams are active. The table indexing assumes valid CA values, with only partial defensive checks.

## Test/Build Signals
Build coverage comes from HD-audio core compilation with HDMI channel-map support. Runtime signals include ALSA channel-map controls, TLV output, `dev_dbg()` messages for selected CA and slot mapping, and playback behavior on stereo, 5.1, 7.1, non-PCM, and hotplug ELD changes.
