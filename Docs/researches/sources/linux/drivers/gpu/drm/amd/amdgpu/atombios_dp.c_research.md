# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atombios_dp.c

## Purpose
`atombios_dp.c` implements legacy AtomBIOS DisplayPort support for AMDGPU. It provides AUX channel transactions through AtomBIOS, DPCD and downstream-port probing, sink type/panel mode discovery, link capacity calculation, mode validation, sink power control, and a two-stage DP link-training sequence.

## Important APIs/Data Structures
Public functions mirror `atombios_dp.h`. Internally, `union aux_channel_transaction` wraps AtomBIOS AUX command versions, and `struct amdgpu_atombios_dp_link_train_info` carries encoder, connector, AUX, DPCD, link clock/lane count, training pattern support, train-set, link status, and retry state. Helpers include AUX transfer assembly, link-configuration search, DP encoder service execution, OUI/downstream-port probing, voltage/pre-emphasis adjustment, training-pattern setup, clock recovery, and channel equalization.

## Control Flow
AUX initialization attaches `amdgpu_atombios_dp_aux_transfer()` to the connector DDC bus and registers it with DRM DP AUX. AUX transfer converts DRM AUX messages into AtomBIOS `ProcessAuxChannelTransaction` scratch-buffer requests, executes the table, translates reply status into errno or byte count, and sets `msg->reply`. DPCD probing reads receiver caps, logs OUI data when supported, and reads downstream ports. Link config chooses the first lane/rate combination that can carry the requested pixel clock and bpp, with special handling for Nutmeg bridges. Link training powers the sink, configures downspread, enhanced frame and link rate/lane count, starts source training, runs clock recovery with voltage retry limits, runs channel equalization with TPS2/TPS3, and then disables training on sink and source.

## Dependencies
The file depends on DRM DP helpers, AMDGPU core, AtomBIOS parser and bit helpers, AtomBIOS encoder setup functions, AMDGPU connector helpers, and AtomBIOS DP encoder service tables. It uses connector private data (`amdgpu_connector_atom_dig`), DDC/AUX channel state, and DPCD capability macros.

## Integration Points
Legacy DP/eDP connector probing uses DPCD, sink type, panel mode, downstream port, and OUI helpers. Modeset code uses link configuration and mode validation before programming encoders/CRTCs. Encoder code is called to set source training patterns and voltage/pre-emphasis. DRM DP helper functions provide standardized DPCD reads/writes, delay calculations, and link-status interpretation.

## Risks
AUX transactions are limited to 16-byte payloads and rely on the AtomBIOS scratch buffer layout; wrong scratch use or table behavior can break DPCD access. `amdgpu_atombios_dp_ds_ports()` clears downstream port data when `drm_dp_dpcd_read()` returns any nonzero value, which is suspicious because positive byte counts usually indicate success. Link-rate selection considers only 1.62, 2.7, and 5.4 Gbps rates and may be insufficient for newer DP rates. Training returns `-1` internally on failures but the public function is void, so callers mainly observe logs and link state.

## Test/Build Signals
Build signals include DRM DP helper and AtomBIOS encoder-service compatibility. Runtime signals include successful AUX reads/writes, valid DPCD dumps, correct selected DP lane count/rate, `MODE_OK` only for modes within link capacity and DP1.2 capability, successful clock recovery/channel equalization logs, and no AUX timeout/error replies during hotplug and modeset.
