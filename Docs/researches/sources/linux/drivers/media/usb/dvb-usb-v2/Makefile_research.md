# Research: sources/linux/drivers/media/usb/dvb-usb-v2/Makefile

## Purpose

`Makefile` maps USB DVB v2 Kconfig symbols to kernel objects and sets include paths for frontend, tuner, and common media headers. It builds the shared DVB USB v2 core and per-device driver modules such as AF9015.

## Important APIs/Data Structures

This file has build rules rather than runtime APIs:

- `dvb_usb_v2-objs := dvb_usb_core.o dvb_usb_urb.o usb_urb.o` defines the shared core composite object.
- `obj-$(CONFIG_DVB_USB_V2) += dvb_usb_v2.o` builds the core.
- `dvb-usb-af9015-objs := af9015.o` and `obj-$(CONFIG_DVB_USB_AF9015) += dvb-usb-af9015.o` build the AF9015 module.
- Similar rules map AF9035, Anysee, AU6610, AZ6007, CE6230, EC168, GL861, LME2510, MXL111SF, RTL28XXU, DVBSky, and ZD1301.
- `ccflags-y` adds include directories for DVB frontends, tuners, and common media code.

## Control Flow

Kbuild evaluates `obj-$(CONFIG_...)` entries according to the configured symbol values. Enabled symbols cause the listed composite objects to be built in or as modules. Composite `*-objs` lines determine which `.o` files are linked into each module.

## Dependencies

- Depends on Kconfig symbols defined in the adjacent `Kconfig`.
- Relies on source files in this directory and headers under `drivers/media/dvb-frontends`, `drivers/media/tuners`, and `drivers/media/common`.
- AF9015 build depends on `af9015.c` and the headers included by `af9015.h`.

## Integration Points

- `DVB_USB_AF9015` from Kconfig selects the `dvb-usb-af9015.o` module built from `af9015.o`.
- `af9015.c` registers as a USB driver using the module name supplied by Kbuild through `KBUILD_MODNAME`.
- Shared include flags allow device drivers in this directory to include demodulator and tuner headers without long relative paths.

## Risks

- A Kconfig symbol without a matching Makefile rule will configure but not build the driver.
- A Makefile object rule without reachable Kconfig can leave dead or confusing build metadata.
- Include path changes can break many drivers at once because the flags are directory-wide.
- The ZD1301 rule differs from the composite module naming pattern by adding `zd1301.o` directly, so mechanical edits should avoid assuming every driver uses a `dvb-usb-*` wrapper.

## Test/Build Signals

- `make M=drivers/media/usb/dvb-usb-v2` with AF9015 enabled should build `dvb_usb_v2.o` and `dvb-usb-af9015.o`.
- Link output should include exactly `af9015.o` for the AF9015 composite module.
- Header include failures in AF9015 usually indicate missing selected dependencies or broken `ccflags-y` paths.
