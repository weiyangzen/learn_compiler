# Research: sources/linux/drivers/media/usb/dvb-usb-v2/Kconfig

## Purpose

`Kconfig` defines the build-time configuration menu for second-generation USB DVB drivers. It exposes the common `DVB_USB_V2` core option and individual USB receiver drivers, including `DVB_USB_AF9015`, with their dependency and auto-selected frontend/tuner support.

## Important APIs/Data Structures

This is Kconfig metadata, not C code. Important symbols include:

- `DVB_USB_V2`: common v2 USB DVB support, depending on `DVB_CORE`, `USB`, `I2C`, and compatible `RC_CORE` state.
- `DVB_USB_AF9015`: Afatech AF9015 DVB-T USB2.0 support, depending on `DVB_USB_V2` and `I2C_MUX`.
- AF9015 selected symbols: `REGMAP`, `DVB_AF9013`, and multiple tuner/frontend modules under `MEDIA_SUBDRV_AUTOSELECT`.
- Other driver symbols in this file include AF9035, Anysee, AU6610, AZ6007, CE6230, DVBSky, EC168, GL861, LME2510, MXL111SF, RTL28XXU, and ZD1301.

## Control Flow

The file controls configuration visibility. Users first enable or select `DVB_USB_V2`; only then are individual device options visible inside the `if DVB_USB_V2` block. Each driver option then controls whether corresponding objects in the Makefile are built in, built as modules, or omitted.

## Dependencies

- Relies on Kconfig symbols from the media, USB, I2C, RC, frontend, and tuner subsystems.
- `DVB_USB_AF9015` specifically depends on `I2C_MUX`, selects `REGMAP`, and selects the AF9013 demodulator plus supported tuners when subdriver autoselection is enabled.

## Integration Points

- `Makefile` uses `obj-$(CONFIG_DVB_USB_V2)` and `obj-$(CONFIG_DVB_USB_AF9015)` to include `dvb_usb_v2.o` and `dvb-usb-af9015.o`.
- `af9015.c` relies on the selected `REGMAP`, `DVB_AF9013`, tuner, and DVB USB v2 core infrastructure.
- Help text points users to firmware documentation and LinuxTV device lists; the AF9015 C file declares the firmware filename.

## Risks

- Missing `select` entries can produce build failures or runtime attach failures when auto-selected subdrivers are expected.
- Overbroad `select` entries increase build footprint and can force dependencies that users did not otherwise need.
- Driver support matrix is split between this file, the Makefile, and USB ID tables in implementation files; keeping all three aligned is required.
- `RC_CORE` dependency is conditional at the core level; remote-control behavior also depends on implementation guarded by `CONFIG_RC_CORE`.

## Test/Build Signals

- Build tests should cover `DVB_USB_V2=m` with `DVB_USB_AF9015=m`, built-in variants, and `MEDIA_SUBDRV_AUTOSELECT` on/off.
- Menu visibility should confirm AF9015 only appears when `DVB_USB_V2` and `I2C_MUX` constraints are satisfied.
- Link success of `af9015.c` indicates selected frontend/tuner symbols and include paths are coherent with the Makefile.
