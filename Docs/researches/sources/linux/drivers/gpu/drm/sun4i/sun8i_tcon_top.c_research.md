# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_tcon_top.c

## Purpose
This file implements the Allwinner TCON TOP platform/component driver. It controls shared display routing registers above individual TCON blocks, exposes helper APIs for mixer-to-TCON and HDMI-source selection, and registers clock gates for TCON TV and DSI outputs.

## Important APIs/Data Structures
`struct sun8i_tcon_top_quirks` declares SoC capabilities such as `has_tcon_tv1` and `has_dsi`. Exported APIs are `sun8i_tcon_top_set_hdmi_src()`, `sun8i_tcon_top_de_config()`, and `sun8i_tcon_top_of_table`. The driver stores runtime state in `struct sun8i_tcon_top` from the header, including mapped registers, bus clock, reset control, onecell clock data, and a spinlock for shared register updates.

## Control Flow
Probe only registers the component through `component_add()`. Binding allocates state, gets reset and bus clock resources, maps MMIO, deasserts reset, enables the bus clock, clears the port/source registers, registers clock-gate providers according to quirks, and publishes the clock provider. Unbind reverses provider registration, clock gate registration, clock enable, and reset state. The exported route helpers validate that the device node matches the TCON TOP table, range-check their indices, lock `reg_lock`, update the relevant bitfields, and unlock.

## Dependencies
The implementation depends on Linux component framework, platform devices, OF matching, reset and clock APIs, MMIO accessors, `FIELD_PREP()`, and dt-binding clock IDs from `sun8i-tcon-top.h`. It includes only local `sun8i_tcon_top.h` for register offsets and state.

## Integration Points
Other sun4i DRM code calls the exported helpers when connecting display engines, TCON outputs, DSI, and HDMI. Device-tree compatible strings select quirks for R40, D1, and H6. The onecell clock provider exposes TCON TOP gates to downstream consumers named through `clock-output-names`.

## Risks
Incorrect mixer or TCON routing can black-screen outputs while still appearing successfully bound. Clock registration relies on `clock-names` and `clock-output-names` order matching the dynamic quirk-selected gates. The unbind loop unregisters any non-null clock pointer, so initialization paths must keep failed entries as ERR/NULL and unwind carefully. Shared `TCON_TOP_GATE_SRC_REG` writes require the spinlock because clock gates and HDMI source bits coexist.

## Test/Build Signals
Build coverage comes from compiling the sun4i DRM driver with the relevant Allwinner SoC compatibles and TCON TOP dt-bindings available. Runtime signals are successful component bind, clock provider registration, absence of validation errors from exported route helpers, and working DSI/HDMI/TV output routing on R40/D1/H6-class hardware.
