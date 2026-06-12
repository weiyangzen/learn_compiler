# Research: sources/linux/drivers/net/wwan/Makefile

## Purpose
`drivers/net/wwan/Makefile` maps WWAN Kconfig symbols to built objects and subdirectories. It is the top-level build manifest for the WWAN core and WWAN drivers.

## Important APIs and Data Structures
This file uses kernel kbuild variables. `obj-$(CONFIG_WWAN) += wwan.o` builds the WWAN core, with `wwan-objs += wwan_core.o`. Other entries map symbols to modules or subdirectories: `wwan_hwsim.o`, `mhi_wwan_ctrl.o`, `mhi_wwan_mbim.o`, `qcom_bam_dmux.o`, `rpmsg_wwan_ctrl.o`, `iosm/`, and `t7xx/`.

## Control Flow
There is no runtime flow. During kbuild, enabled `CONFIG_*` symbols expand `obj-y` or `obj-m` entries, causing either built-in or module objects to be compiled. For `CONFIG_IOSM`, kbuild descends into the `iosm/` subdirectory.

## Dependencies
The file depends on symbols defined in `drivers/net/wwan/Kconfig` and kernel kbuild conventions. It delegates IOSM object composition to `drivers/net/wwan/iosm/Makefile`.

## Integration Points
The listed IOSM files are reachable only through the `obj-$(CONFIG_IOSM) += iosm/` line and then the IOSM subdirectory Makefile. This file also ensures `wwan_core.o` is linked into `wwan.o` when the WWAN core is selected.

## Risks
Object names must match source filenames and Kconfig symbols exactly. A missing subdirectory entry would make IOSM code unreachable even if Kconfig allows it. Conversely, adding an object without a Kconfig guard could create unwanted dependencies in unrelated builds.

## Test/Build Signals
Build validation should cover `CONFIG_WWAN=y/m`, `CONFIG_IOSM=y/m`, and allmodconfig. `make drivers/net/wwan/` should descend into `iosm/` only when `CONFIG_IOSM` is enabled.
