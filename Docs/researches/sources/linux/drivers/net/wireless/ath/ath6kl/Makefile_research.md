# Research: sources/linux/drivers/net/wireless/ath/ath6kl/Makefile

## Purpose
This Makefile declares how ath6kl core and bus-specific kernel modules are composed from source objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_ATH6KL) += ath6kl_core.o` builds the shared core module.
- `ath6kl_core-y` aggregates core objects: debug, HIF, HTC mailbox/pipe, BMI, cfg80211, init, main, txrx, WMI, core, and recovery.
- `ath6kl_core-$(CONFIG_NL80211_TESTMODE) += testmode.o` conditionally adds testmode support.
- `ath6kl_core-$(CONFIG_ATH6KL_TRACING) += trace.o` conditionally adds trace support.
- `obj-$(CONFIG_ATH6KL_SDIO) += ath6kl_sdio.o` with `sdio.o` builds SDIO support.
- `obj-$(CONFIG_ATH6KL_USB) += ath6kl_usb.o` with `usb.o` builds USB support.
- `CFLAGS_trace.o := -I$(src)` lets the tracing framework find the local trace header.

## Control Flow
The Makefile is evaluated by kbuild. Kconfig symbols decide whether the shared core object and bus modules are built, and conditional per-feature object lists extend the core module when testmode or tracing is enabled.

## Dependencies
The file depends on kbuild conventions, the Kconfig symbols defined for ath6kl, and the presence of the listed `.c` files. Trace compilation depends on a local include path so generated trace code can include `trace.h`.

## Integration Points
- Couples the Kconfig options to actual module artifacts.
- Ensures `bmi.c`, `cfg80211.c`, and `core.c` are linked into `ath6kl_core.o`.
- Leaves SDIO and USB transport code as independent modules that depend on the shared core module.
- Hooks optional nl80211 testmode and ath6kl tracing into the same core module.

## Risks
- Missing an object in `ath6kl_core-y` can produce link failures or disabled runtime paths.
- Adding bus code to the wrong module would break module dependency and probe behavior.
- Trace builds are sensitive to the include path; removing `CFLAGS_trace.o` can break generated trace inclusion.
- Conditional feature objects must match the preprocessor guards in code.

## Test/Build Signals
- Build with `CONFIG_ATH6KL=m/y`, `CONFIG_ATH6KL_SDIO`, `CONFIG_ATH6KL_USB`, `CONFIG_NL80211_TESTMODE`, and `CONFIG_ATH6KL_TRACING` combinations.
- Link success of `ath6kl_core.o`, `ath6kl_sdio.o`, and `ath6kl_usb.o` confirms object membership.
- Tracing builds should compile `trace.o` without include-path errors.
