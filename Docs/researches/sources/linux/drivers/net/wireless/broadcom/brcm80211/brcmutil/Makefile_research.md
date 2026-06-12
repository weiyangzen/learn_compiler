# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmutil/Makefile

## Purpose
This Makefile fragment builds the shared Broadcom 802.11 utility module used by brcm80211 drivers.

## Important APIs/Data Structures
It adds `-I $(src)/../include` to `ccflags-y`, builds `brcmutil.o` when `CONFIG_BRCMUTIL` is enabled, and composes that object from `utils.o` and `d11.o`.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_BRCMUTIL)` to include or omit the utility module. When included, it compiles the two listed object files and links them into `brcmutil.o`.

## Dependencies
The include path points at the local `include` directory containing `brcmu_utils.h`, `brcmu_wifi.h`, and `brcmu_d11.h`. Build inclusion depends on the `CONFIG_BRCMUTIL` Kconfig symbol.

## Integration Points
Broadcom wireless drivers select or depend on `BRCMUTIL` to access exported packet-queue, channel-spec, formatting, and buffer helpers. This file supplies the shared module those drivers link against.

## Risks
Missing the include path breaks local angle-bracket includes such as `<brcmu_utils.h>`. Adding new utility source files requires updating `brcmutil-objs`; otherwise symbols will be declared but not linked.

## Test/Build Signals
Build with `CONFIG_BRCMUTIL=m` and `CONFIG_BRCMUTIL=y` to confirm module and built-in paths. Link checks should confirm exported symbols from `utils.c` and `d11.c` are available to Broadcom wireless drivers.
