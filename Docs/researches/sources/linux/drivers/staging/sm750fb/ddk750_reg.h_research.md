# Research: sources/linux/drivers/staging/sm750fb/ddk750_reg.h

## Purpose
`ddk750_reg.h` is the central SM750/SM750LE register definition header. It gives symbolic offsets and bit masks for system control, GPIO, display timing, panel/CRT frame buffer state, palette RAM, cursor/display controls, and SM750LE-specific registers so the rest of the framebuffer driver can perform MMIO register programming without raw constants.

## Important APIs/Data Structures
This file exposes preprocessor constants rather than functions or structures. The most important groups are `SYSTEM_CTRL`, `MISC_CTRL`, `GPIO_MUX`, `GPIO_DATA`, `GPIO_DATA_DIRECTION`, panel registers such as `PANEL_DISPLAY_CTRL`, `PANEL_FB_ADDRESS`, and `PANEL_WINDOW_*`, CRT registers such as `CRT_DISPLAY_CTRL` and `CRT_FB_ADDRESS`, and SM750LE variants such as `DISPLAY_CONTROL_750LE`, `GPIO_DATA_SM750LE`, and `DE_STATE1/DE_STATE2`.

## Control Flow
There is no executable control flow. Runtime behavior comes from callers combining these offsets and masks with `peek32()` and `poke32()` style accessors from the DDK layer. The definitions control register selection, field clearing, field setting, and polling conditions in the hardware code.

## Dependencies
The macros assume Linux `BIT()` is available through including translation units. The header is included by SM750 DDK and framebuffer implementation files, notably software I2C and hardware mode-setting code.

## Integration Points
`ddk750_swi2c.c` uses the GPIO and SM750LE GPIO definitions to bit-bang I2C. `sm750_hw.c` uses display, DPMS, panel, CRT, palette, engine-state, and SM750LE display constants. `sm750_accel.h` supplies the drawing engine sub-register map separately, but `ddk750_reg.h` still carries engine wait and abort status bits used by `hw_sm750*_de_wait()`.

## Risks
Incorrect masks or offsets can corrupt hardware state because the callers write directly to MMIO. Some fields encode hardware variants; using non-LE fields on SM750LE, or vice versa, can break display output. The header also has no type safety, so register and field mixups are only caught by review or hardware tests.

## Test/Build Signals
Build coverage comes from compiling the SM750 framebuffer driver and any DDK files including this header. Runtime validation requires probing supported SM750 hardware, setting modes, blanking/unblanking outputs, using GPIO-backed I2C on SM750LE, and exercising 2D acceleration paths that poll `DE_STATE*` or `SYSTEM_CTRL` status bits.
