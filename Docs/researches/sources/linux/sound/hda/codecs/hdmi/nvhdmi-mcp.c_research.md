# Research: sources/linux/sound/hda/codecs/hdmi/nvhdmi-mcp.c

## Purpose
Provides legacy NVIDIA MCP HDMI codec support for older two-channel and eight-channel codecs that do not use the generic multi-pin HDMI parser path.

## Important APIs/Data Structures
- Model IDs `MODEL_2CH` and `MODEL_8CH` select simple two-channel or special multi-converter eight-channel behavior.
- Vendor verbs `Nv_VERB_SET_Channel_Allocation`, `Nv_VERB_SET_Info_Frame_Checksum`, and audio protection verbs program legacy NVIDIA HDMI hardware.
- Fixed NIDs define the master converter/pin and four converter NIDs used for 8-channel playback.
- `nvhdmi_pcm_playback_8ch_7x` overrides PCM open/close/prepare for 8-channel stream programming.
- Channel constraint lists restrict affected codecs to 2/8 or 2/6/8 channel counts.

## Control Flow
- Probe uses `snd_hda_hdmi_simple_probe()` with fixed converter and pin NIDs, overrides advertised PCM formats, enables the NVIDIA DP infoframe workaround, and configures 8-channel mode when requested by device ID.
- Init writes the two-channel or eight-channel basic initialization verb sequence and enables audio protection/output pins.
- 8-channel prepare programs stream id and format into the master converter plus each paired converter, updates SPDIF control bits when needed, and writes legacy infoframe channel allocation/checksum.
- 8-channel close clears stream ids and formats on all converters, restores a valid 8-channel infoframe state, and closes the generic digital multi-out path.
- Build controls adds simple HDMI controls and, for 8-channel codecs, adds ALSA channel-map controls with codec-specific channel masks.

## Dependencies
- Depends on `simplehdmi.c` exported helpers, generic HDMI data structures, ALSA HDA multi-out/SPDIF helpers, and channel-map control helpers.
- Device-specific behavior is selected from `snd_hda_id_nvhdmi_mcp[]`.

## Integration Points
- Registers `nvhdmi_mcp_driver` for old NVIDIA MCP/GPU HDMI codec IDs.
- Uses shared simple HDMI build/init/unsolicited-event paths, but replaces PCM stream callbacks for 8-channel hardware.
- Shares `SUPPORTED_RATES`, `SUPPORTED_MAXBPS`, and `SUPPORTED_FORMATS` from `hdmi_local.h`.

## Risks
- Uses fixed NIDs and vendor verbs, so it is only safe for the listed legacy codec IDs.
- Infoframe checksum/channel allocation is manually computed for a small set of channel counts.
- SPDIF status reset handling writes multiple converter nodes and must remain consistent across all active converter lanes.
- Channel-map masks are keyed by vendor ID; missing or wrong entries can expose invalid layouts.

## Test/Build Signals
- Build signal: module imports `SND_HDA_CODEC_HDMI` and links with simple HDMI helpers.
- Runtime signals: legacy MCP codecs expose one HDMI PCM, 8-channel models accept only valid channel counts, channel-map controls appear for 8-channel models, and prepare/close correctly program or clear all converter NIDs.
