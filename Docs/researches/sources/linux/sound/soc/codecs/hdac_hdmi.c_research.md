# Research: sources/linux/sound/soc/codecs/hdac_hdmi.c

## Purpose
Implements the Intel HD-audio HDMI/DisplayPort ASoC codec driver. It discovers HDMI converters and pins, creates playback DAIs and dynamic DAPM routing, handles ELD/jack notifications through the DRM audio component, programs stream formats/channel maps/infoframes, and manages runtime display/link power.

## Important APIs/Data Structures
`struct hdac_hdmi_priv` owns the HDAC device, component/card pointers, converter/pin/PCM lists, DAI map, channel-map ops, driver data, and generated DAI drivers. `struct hdac_hdmi_cvt` stores converter NID and PCM capabilities. `struct hdac_hdmi_pin` and `struct hdac_hdmi_port` model pins, MST ports, mux connections, ELD data, jack pins, and DAPM work. `struct hdac_hdmi_pcm` tracks converter attachment, port list, jack, stream tag, format, channels, channel map, and ELD control. DAI ops implement startup, shutdown, hw_params, and set_stream.

## Control Flow
HDAC device probe allocates private state, registers channel-map callbacks, powers display audio, enables Intel vendor features, scans AFG child nodes for digital audio-out converters and pin widgets, creates DAIs from converter capabilities, initializes DAI-to-converter mapping, refreshes widgets, and registers the ASoC component. Component probe builds dynamic converter/pin/mux widgets and routes, registers DRM audio ELD notification callbacks, senses all pins, stores the ALSA card, adds a runtime-PM device link, and suspends the codec. PCM startup finds a connected valid-ELD port and applies ELD-based constraints. DAPM power events program pin power/output/mute/infoframes and converter stream IDs/formats. ELD notifications update port state, jack reporting, DAPM pin state, and ELD control notifications.

## Dependencies
Depends on HD-audio codec/ext bus APIs, HDA i915/DRM audio component hooks, DRM ELD helpers, HDMI infoframe helpers, ALSA SoC DAPM/jack/control APIs, PCM constraint helpers, HDAC channel-map helpers, runtime PM, and Intel HDMI HDA codec IDs.

## Integration Points
Registers an `hdac_driver` named `HDMI HDA Codec` for Intel display codec IDs. Generated DAI names are `intel-hdmi-hifi<N>` with streams `hifi<N>`. DRM audio component callbacks map display pins/ports to HDAC pins and trigger ELD refresh. Machine drivers consume the generated DAIs and DAPM routes/mux controls.

## Risks
The driver has several fixed limits and assumptions: max 3 converters, 3 ports, 32 connections, Intel-specific pin-to-port mapping, and filtered-out 44.1/88.2/176.4 kHz rates. Dynamic route index calculations, MST port selection, ELD validity, jack event counting, and runtime PM/link/display-power balancing are all sensitive integration points. PCM open intentionally succeeds without a valid port to satisfy userspace probing, so stream failure may occur later if routing remains invalid.

## Test/Build Signals
Build should validate DRM/HDAC/ASoC dependencies, the HDA device ID table, runtime PM ops, and module init/exit. Runtime signals include converter/pin enumeration, generated DAIs, DAPM mux controls, ELD hex dumps on connection, jack reports, constrained PCM formats/rates from ELD, programmed HDMI/DP infoframes, and clean runtime suspend/resume with display power toggling.
