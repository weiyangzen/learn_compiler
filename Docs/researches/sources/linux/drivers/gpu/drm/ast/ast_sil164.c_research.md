# Research: sources/linux/drivers/gpu/drm/ast/ast_sil164.c

## Purpose
`ast_sil164.c` initializes the AST driver's Silicon Image SIL164-style TMDS/DVI output as a DRM encoder plus DVI-I connector with DDC-backed mode probing and BMC-friendly fallback modes.

## Important APIs/Data Structures
The main entry point is `ast_sil164_output_init()`. Static DRM vtables include `ast_sil164_encoder_funcs`, `ast_sil164_connector_funcs`, and `ast_sil164_connector_helper_funcs`. It uses `struct ast_connector` to track `physical_status` separately from the always-connected logical status returned to DRM.

## Control Flow
Initialization creates a DDC adapter, initializes a `DRM_MODE_ENCODER_TMDS` encoder, initializes a `DRM_MODE_CONNECTOR_DVII` connector with DDC, attaches helper callbacks, configures polling, stores initial physical status, and attaches encoder to connector. Mode probing reads EDID when physical DDC detection is connected; otherwise it clears EDID and adds no-EDID modes up to 4096x4096 with 1024x768 preferred.

## Dependencies
The file depends on DRM atomic connector helpers, EDID/probe helpers, `ast_ddc.h`, and AST device/output structures from `ast_drv.h`.

## Integration Points
The output initializer is selected by AST output-detection code. Connector detection updates `epoch_counter` when physical DDC state changes but returns `connector_status_connected` so BMC remote-console workflows retain usable modes.

## Risks
Logical always-connected behavior can expose modes when no monitor is attached. Error paths after DDC or encoder creation do not explicitly unwind earlier initialized objects in this file, relying on DRM/device cleanup patterns.

## Test/Build Signals
Build requires AST DDC and DRM helper symbols. Runtime signals are DVI connector registration, hotplug polling updates, EDID modes when attached, and fallback 1024x768 preference when detached.
