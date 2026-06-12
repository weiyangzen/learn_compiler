# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf.h

## Purpose
This header defines the shared state, constants, debug helpers, and core register/control API for the MxL111SF driver family.

## Important APIs/Data Structures
Important constants include endpoint IDs, transfer size, chip revision IDs, device modes, and debug flags. `struct mxl111sf_adap_state` stores per-frontend alt mode, GPIO mode, device mode, clock phase, and saved init/sleep callbacks. `struct mxl111sf_state` stores the parent DVB USB device, GPIO expander info, chip IDs, mode state, EEPROM data, message buffers/locks, frontend lock, and optional media-controller tuner entity. `struct mxl111sf_reg_ctrl_info` represents masked register writes.

## Control Flow
The header has no runtime control flow, but its macros shape error/debug behavior. `mxl_fail()` tests negative returns and optionally logs line numbers when advanced debugging is enabled.

## Dependencies
It includes `dvb_usb.h`, `tveeprom`, and media entity headers. Consumers rely on Linux mutex, USB, I2C, DVB frontend, and media-controller types.

## Integration Points
All MXL submodules include this header. `mxl111sf.c` implements the declared control and register APIs; demod, tuner, GPIO, I2C, and PHY code call them or use the shared state layout.

## Risks
The state struct is shared across independent submodules, so layout and semantics are tightly coupled. Debug macros depend on context-specific header inclusion for external modules. Conditional `USING_ENUM_mxl111sf_current_mode` leaves an unused enum path disabled.

## Test/Build Signals
Build validation comes from all MXL sources compiling against the same shared definitions. Runtime signals include coherent debug output, correct chip revision handling, and stable multi-frontend adapter state transitions.
