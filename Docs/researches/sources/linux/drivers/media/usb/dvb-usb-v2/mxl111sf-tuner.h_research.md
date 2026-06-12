# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.h

## Purpose
This header declares the MxL111SF tuner attachment API, IF-frequency enumeration, and callback configuration passed by the parent USB driver.

## Important APIs/Data Structures
`enum mxl_if_freq` lists supported IF output selections from 4.0 MHz through 44 MHz. `struct mxl111sf_tuner_config` contains IF selection, spectrum inversion, register read/write/program callbacks, top-master control, and optional antenna hunting callback. `mxl111sf_tuner_attach()` installs tuner ops on an existing DVB frontend or returns a disabled-driver stub.

## Control Flow
Compile-time flow uses `IS_ENABLED(CONFIG_DVB_USB_MXL111SF)` to choose the real extern declaration or a stub. Runtime flow is in `mxl111sf-tuner.c`.

## Dependencies
It depends on `<media/dvb_frontend.h>` and `mxl111sf.h` for frontend and shared MXL types.

## Integration Points
`mxl111sf.c` provides the callback table and calls attach after frontend attachment. Demod code later invokes tuner ops during `set_frontend`.

## Risks
Callback omission causes implementation-time `-EINVAL`. IF-frequency and inversion settings affect external IF output only, so wrong values may break tuner-mode or external demod configurations without affecting pure SoC mode.

## Test/Build Signals
Build should validate against `mxl111sf-tuner.c`. Runtime signals are successful tuner attach, valid `set_params`, RF lock, IF frequency reporting, and antenna hunt invocation when configured.
