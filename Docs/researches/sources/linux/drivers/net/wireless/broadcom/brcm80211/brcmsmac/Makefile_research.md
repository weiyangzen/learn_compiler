# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/Makefile

## Purpose
This Makefile fragment defines how the Broadcom 802.11n soft-MAC driver is built. It selects include paths, lists the objects that compose `brcmsmac.o`, and conditionally adds LED support.

## Important APIs/Data Structures
The important build variables are `ccflags-y`, `brcmsmac-y`, `brcmsmac-$(CONFIG_BRCMSMAC_LEDS)`, and `obj-$(CONFIG_BRCMSMAC)`. The object list includes mac80211 glue, firmware loader, AMPDU, antenna selection, channel/regulatory handling, main control, PHY shim, PMU, rates, space-time formatting, AI utilities, PHY implementations/tables, DMA, trace events, and debugfs/logging.

## Control Flow
There is no C control flow. Kbuild compiles the listed objects and links them into the `brcmsmac` module or built-in object when `CONFIG_BRCMSMAC` is enabled.

## Dependencies
The fragment depends on headers in the current directory, `phy/`, and `../include`. Optional `led.o` depends on `CONFIG_BRCMSMAC_LEDS`.

## Integration Points
This file determines which implementation units participate in the driver. In this work item, it directly includes `ampdu.o`, `antsel.o`, `channel.o`, `aiutils.o`, `brcms_trace_events.o`, and `debug.o`, making their public interfaces available to the final module.

## Risks
Removing or reordering objects can expose missing symbol dependencies at link time. Include path changes can affect local header resolution. Trace and debug objects are part of the normal driver build, so failures there break the whole module even when tracing/debug features are runtime-optional.

## Test/Build Signals
Primary validation is successful build with `CONFIG_BRCMSMAC=m` or built-in. Additional signals are successful builds with and without `CONFIG_BRCMSMAC_LEDS`, and with tracing/debug configs toggled.
