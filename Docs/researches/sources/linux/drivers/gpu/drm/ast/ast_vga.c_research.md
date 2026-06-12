# Research: sources/linux/drivers/gpu/drm/ast/ast_vga.c

## Purpose
`ast_vga.c` initializes the AST analog VGA output as a DRM DAC encoder and VGA connector, including DDC detection and fallback mode handling suitable for BMC deployments.

## Important APIs/Data Structures
The main entry point is `ast_vga_output_init()`. Static vtables define encoder cleanup, connector atomic lifecycle, and connector helper callbacks. The AST-specific connector wrapper stores `physical_status`.

## Control Flow
Initialization creates the DDC bus, registers a `DRM_MODE_ENCODER_DAC`, initializes a `DRM_MODE_CONNECTOR_VGA`, attaches helpers, disables interlace/doublescan, enables connect/disconnect polling, records physical status, and attaches the encoder. Detection records DDC status and increments `epoch_counter` on physical changes, but always returns connected. Mode probing uses EDID only when physically connected; otherwise it installs no-EDID modes with 1024x768 preferred.

## Dependencies
The file depends on DRM atomic state, EDID, probe helpers, AST DDC creation, and AST output storage from `ast_drv.h`.

## Integration Points
This is the analog-output counterpart to the SIL164 DVI output code. AST output selection calls it when the detected or configured transmitter is VGA.

## Risks
Always-connected logical status can confuse consumers that expect disconnect status, but it preserves BMC console usability. As in the SIL164 path, partial init failures depend on outer cleanup to release previously initialized resources.

## Test/Build Signals
Runtime signals are VGA connector creation, DDC-backed EDID modes on real monitors, fallback mode availability without monitor DDC, and hotplug polling causing mode-list refresh through epoch changes.
