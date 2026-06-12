# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-demod.h

## Purpose
This header declares the attachment contract for the MxL111SF DVB-T demodulator module and the callback table used to access registers through the parent USB bridge.

## Important APIs/Data Structures
`struct mxl111sf_demod_config` contains `read_reg`, `write_reg`, and `program_regs` callbacks taking `struct mxl111sf_state`. `mxl111sf_demod_attach()` returns a `struct dvb_frontend *` when the driver is enabled, or a stub returning `NULL` when `CONFIG_DVB_USB_MXL111SF` is disabled.

## Control Flow
The header has compile-time control flow around `IS_ENABLED(CONFIG_DVB_USB_MXL111SF)`. Runtime attachment flow is implemented in `mxl111sf-demod.c`; callers pass a shared MXL state and callback table.

## Dependencies
It depends on `<media/dvb_frontend.h>` and `mxl111sf.h` for DVB frontend and MXL state/reg-table types. The fallback stub uses `printk()` to report disabled Kconfig state.

## Integration Points
`mxl111sf.c` includes this header and supplies the callback table backed by `mxl111sf_read_reg()`, `mxl111sf_write_reg()`, and `mxl111sf_ctrl_program_regs()`. The returned frontend is later augmented with tuner ops.

## Risks
The config callbacks are optional at the type level but missing callbacks produce `-EINVAL` inside the implementation. The disabled-driver stub can hide missing Kconfig selections until runtime attach fails.

## Test/Build Signals
Build should confirm prototypes match the implementation and that disabled builds still compile via the inline stub. Runtime attach should succeed only when the MxL111SF driver and parent USB state are available.
