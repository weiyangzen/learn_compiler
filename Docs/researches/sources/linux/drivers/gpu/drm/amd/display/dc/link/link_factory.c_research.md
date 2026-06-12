# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_factory.c

## Purpose
Builds the link service dispatch table and owns creation/destruction of `dc_link` objects for physical and DPIA endpoints. It wires link subsystems into `struct link_service` and initializes per-link BIOS, DDC, HPD, encoder, panel, and connector state.

## Important APIs/Data Structures
- Exports `link_create_link_service`, `link_destroy_link_service`, `link_create`, and `link_destroy`.
- Constructs `struct link_service` by assigning function pointers for factory, detection, resource, validation, DPMS, DDC, DP capability, DP PHY/DPIA, IRQ, panel control, panel replay, CTS, and trace categories.
- Uses `struct link_init_data`, `struct dc_link`, BIOS object IDs, `struct encoder_init_data`, `struct ddc_service_init_data`, and `struct panel_cntl_init_data`.

## Control Flow
- Service construction calls category-specific initializers to populate function pointers.
- Physical link construction reads connector/source objects from BIOS, handles external DP bridge encoders, resolves transmitter/analog engine, creates DDC, initializes HPD IRQ sources, creates link encoder, maps connector ID to signal type, creates panel control for eDP/LVDS, records device tags and integrated-info channel/capability data, and programs HPD filtering.
- DPIA construction builds a synthetic DisplayPort connector, marks endpoint as USB4 DPIA and flexible DIG mapping, creates a DPIA-aware DDC service, records DPIA port index, and sets unsupported PSR/replay defaults.
- Destruction releases DDC, panel control, link encoder/resource tracking, local sink, and remote sinks.

## Dependencies
- Includes link subsystem headers for detection/resource/validation/DPMS, DDC, DP capability, DPIA, IRQ, PHY/training, eDP panel control, panel replay, HPD, GPIO, and atom firmware.
- Depends heavily on BIOS callbacks and resource pool factory callbacks.

## Integration Points
- Provides the central `link_service` consumed by other DC layers via `dc->link_srv`.
- Link detection, DPMS, validation, and HWSS code all depend on state initialized here: connector signal, endpoint type, DDC, HPD sources, link encoder, chip caps, and panel control.

## Risks
- Error unwinding must avoid double-destroying partially initialized DDC/panel/link encoder objects.
- Connector and encoder mapping is BIOS-data dependent; unsupported or malformed BIOS object tables lead to link creation failure.
- Resource tracking for `link_encoders[]` and `dig_link_enc_count` must stay consistent with flexible DIG mapping and virtual links.
- SmartMux/eDP filtering can skip secondary eDP links depending on configuration.

## Test/Build Signals
- Build validates the large service table against all subsystem APIs.
- Runtime validation should cover physical DP/HDMI/DVI/VGA/eDP/LVDS, external DP bridge, DPIA link creation, link destruction, and failure paths for missing DDC or encoder resources.
