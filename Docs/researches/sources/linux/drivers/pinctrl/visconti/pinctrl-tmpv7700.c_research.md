# Research: sources/linux/drivers/pinctrl/visconti/pinctrl-tmpv7700.c

## Purpose
This file provides the Toshiba Visconti TMPV7700-series pinctrl data and platform driver. It describes TMPV7700 pin electrical-control registers, mux groups, functions, GPIO mux settings, and the SoC-specific register unlock sequence.

## Important APIs/Data Structures
Register constants define key/control, pinmux, I/O selection, drive-select, pull-enable, and pull-select offsets. `pins_tmpv7700` contains `struct visconti_desc_pin` entries built with `VISCONTI_PIN`, pairing each pin with drive and pull register positions. `groups_tmpv7700` uses `VISCONTI_PIN_GROUP` to combine pin arrays with mux register masks and values. `functions_tmpv7700` exposes function names to group arrays. `gpio_mux_tmpv7700` maps pins to GPIO mux settings. `tmpv7700_pinctrl_data` packages these tables for the common driver.

## Control Flow
`tmpv7700_pinctrl_init()` registers the platform driver at `arch_initcall` time. Probe calls `visconti_pinctrl_probe()` with TMPV7700 data. The common probe eventually invokes `tmpv7700_pinctrl_unlock()`, which writes `1` to `REG_KEY_CTRL` and the magic value `0x4932f70e` to `REG_KEY_CMD`.

## Dependencies
This file depends on Linux platform-device and pinctrl headers plus `pinctrl-common.h`. It relies on `pinctrl-common.c` for all pinctrl operation handling.

## Integration Points
Device-tree matching uses compatible string `toshiba,tmpv7708-pinctrl`. The platform driver is named `tmpv7700-pinctrl`. Function and group names from this file are the DT-facing vocabulary used by board pinctrl states.

## Risks
The unlock sequence is SoC-specific and must run before meaningful register writes. Mux register masks and GPIO mux entries are hand-authored hardware data; wrong offsets or masks can alter unrelated pin functions. The compatible string mentions TMPV7708 while the driver/data name uses TMPV7700, so binding documentation and DTs must keep that family naming clear.

## Test/Build Signals
Build should compile when `CONFIG_PINCTRL_TMPV7700=y`. Runtime signals include platform-driver registration at arch init, matching the TMPV7708 compatible node, successful common probe, unlock writes, and functional pinmux/pinconf changes for configured groups.
