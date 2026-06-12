# Research: sources/linux/sound/soc/qcom/qdsp6/q6routing.c

## Purpose

`q6routing.c` implements the legacy Q6ADM routing component. It exposes ASoC DAPM mixers that connect multimedia frontend sessions to LPASS backend ports, records per-port PCM parameters, opens ADM COPPs, and programs the ADM matrix map when streams start.

## Important APIs/Data Structures

- `struct session_data` tracks FE/BE binding state: port ID, path type, app parameters, sample format, opened COPPs, and a COPP bitmap.
- `struct msm_routing_data` holds all frontend sessions, per-AFE-port backend parameters, the component device, and a mutex.
- `q6routing_stream_open()` opens a C0PP with `q6adm_open()` and calls `q6adm_matrix_map()`.
- `q6routing_stream_close()` closes all COPPs associated with a frontend.
- Large `snd_kcontrol_new`, DAPM widget, and route tables define RX and TX routing controls for MI2S, SLIMbus, TDM, codec DMA, HDMI, DisplayPort, USB, and eight multimedia frontends.

## Control Flow

Probe allocates the global routing state and registers an ASoC component. Component probe initializes session port IDs and frontend IDs to `-1`. Mixer `put` callbacks assign or clear `session->port_id` and update DAPM power. Backend `hw_params` records sample rate, channels, bit depth, and ADM path type into `port_data[be_id]`. On FE stream open, `q6routing_stream_open()` copies the selected backend parameters into the session, opens a COPP, builds a route payload from active COPPs, and maps the session through ADM.

## Dependencies

The driver depends on Q6AFE port IDs, Q6ASM frontend IDs, Q6ADM COPP/matrix APIs, ASoC DAPM and control APIs, and OF compatible `qcom,q6adm-routing`.

## Integration Points

Q6ASM DAI code calls the exported open/close functions. Machine DAPM controls select routes before PCM startup. Backend DAI `hw_params` feed the parameters required for ADM path creation.

## Risks

`routing_data` is a singleton, so multiple instances would conflict. Session indexes assume `stream_id - 1` is valid. Mixer state must be established before stream open, or the open path fails. Route tables are broad and string-sensitive, making DAPM naming regressions easy.

## Test/Build Signals

Build requires Q6ADM/Q6AFE/Q6ASM symbols and DT binding IDs. Runtime signals include visible mixer controls, successful DAPM route toggles, successful stream open after selecting a backend, and matching `q6adm_close()` calls on stream shutdown.
