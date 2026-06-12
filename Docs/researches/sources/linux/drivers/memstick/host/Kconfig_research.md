# Research: sources/linux/drivers/memstick/host/Kconfig

## Purpose
This Kconfig file defines selectable MemoryStick host-controller drivers. It lets kernel configuration choose TI FlashMedia, JMicron JMB38x, Ricoh R5C592, and Realtek USB MemoryStick host support.

## Important APIs and Data Structures
- `config MEMSTICK_TIFM_MS`: tristate option for TI Flash Media MemoryStick support; depends on `PCI` and selects `TIFM_CORE`.
- `config MEMSTICK_JMICRON_38X`: tristate option for JMicron JMB38X MemoryStick PCI readers; depends on `PCI`.
- `config MEMSTICK_R592`: tristate option for Ricoh R5C592 PCI readers; depends on `PCI`.
- `config MEMSTICK_REALTEK_USB`: tristate option for Realtek RTS5129/39 USB MemoryStick interface; depends on `MISC_RTSX_USB`.

## Control Flow
Kconfig has declarative control flow. A top-level comment groups MemoryStick host controller drivers. Each tristate symbol becomes visible only when its dependencies are met. The selected symbol then drives object inclusion in the sibling Makefile.

## Dependencies
- PCI-backed drivers require `PCI`.
- TI support additionally selects `TIFM_CORE`, while its help notes that a separate TIFM PCI adapter driver may also be needed.
- Realtek USB support depends on the common Realtek USB card-reader driver symbol `MISC_RTSX_USB`.

## Integration Points
- The symbols here are consumed by `sources/linux/drivers/memstick/host/Makefile`.
- Help text identifies module names: `tifm_ms`, `jmb38x_ms`, `r592`, and `rts5139_ms` for Realtek USB.
- These host drivers provide the lower memstick host interface used by core block drivers such as `ms_block.c` and `mspro_block.c`.

## Risks
- The Realtek help text names module `rts5139_ms`, while the Makefile object is `rtsx_usb_ms.o`; packaging or user documentation can be confusing if module naming changes elsewhere.
- `select TIFM_CORE` can enable a dependency without guaranteeing the matching host adapter driver is configured.
- Missing PCI or MISC_RTSX_USB dependencies hide driver options and can look like absent MemoryStick support.

## Test and Build Signals
- `make menuconfig` should present the four options when dependencies are satisfied.
- Enabling each symbol as `m` should cause the corresponding Makefile object to be built as a module.
- Negative build checks include configs without `PCI` or without `MISC_RTSX_USB`, where dependent symbols should not be selectable.
