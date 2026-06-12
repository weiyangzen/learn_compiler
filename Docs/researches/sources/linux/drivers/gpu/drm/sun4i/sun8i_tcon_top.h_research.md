# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_tcon_top.h

## Purpose
This header defines the register layout, bitfields, runtime state, OF match table export, and route helper prototypes for the Allwinner TCON TOP block.

## Important APIs/Data Structures
Important constants include `TCON_TOP_PORT_SEL_REG`, `TCON_TOP_GATE_SRC_REG`, `TCON_TOP_PORT_DE0_MSK`, `TCON_TOP_PORT_DE1_MSK`, `TCON_TOP_HDMI_SRC_MSK`, and gate bit positions for TV0, TV1, and DSI. `struct sun8i_tcon_top` carries bus clock, onecell clock data, MMIO base, reset control, and `reg_lock`.

## Control Flow
The header does not implement flow itself. It supports the `.c` file by giving offset macros used for route updates and clock gate registration, and by declaring exported helper functions used by the broader display driver.

## Dependencies
It includes clock, clock-provider, reset, and spinlock kernel headers. The macros rely on common bit operations such as `GENMASK()` and `BIT()` via included kernel headers in translation units.

## Integration Points
`sun8i_tcon_top_of_table` is used by `sun4i_drv` and this driver to identify TCON TOP nodes. `sun8i_tcon_top_set_hdmi_src()` and `sun8i_tcon_top_de_config()` are the public integration hooks for display pipeline routing.

## Risks
Register offset or mask mistakes affect all users of the shared TCON TOP hardware. `CLK_NUM` is fixed at three, so SoC quirk handling in the implementation must not expose more gates than this storage allows.

## Test/Build Signals
Successful compilation of `sun8i_tcon_top.c` validates the declarations and register macros syntactically. Hardware validation requires route programming to produce the expected display output and no clock provider lookup failures.
