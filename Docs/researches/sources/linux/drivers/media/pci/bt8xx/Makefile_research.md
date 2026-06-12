# Research: sources/linux/drivers/media/pci/bt8xx/Makefile

## Purpose

This Makefile describes how the Bt8xx media drivers are compiled within the kernel build system. It assembles the multi-object `bttv` analog driver, conditionally builds the Bt878 DVB support objects, and adds include paths for DVB frontend and tuner headers used by this driver directory.

## Important APIs/Data Structures

- `bttv-objs`: lists the object files linked into the `bttv.o` composite module/object. In this subset, notable entries include `bttv-cards.o`, `bttv-audio-hook.o`, and `btcx-risc.o`.
- `obj-$(CONFIG_VIDEO_BT848) += bttv.o`: builds the analog bttv driver when the Kconfig symbol is enabled.
- `obj-$(CONFIG_DVB_BT8XX) += bt878.o dvb-bt8xx.o dst.o dst_ca.o`: builds the DVB/ATSC support objects when the DVB Bt8xx Kconfig symbol is enabled.
- `ccflags-y`: adds include paths for `drivers/media/dvb-frontends` and `drivers/media/tuners`.

## Control Flow

The kernel build system expands each `obj-$(CONFIG_...)` assignment based on the final configuration. If `VIDEO_BT848` is built in or as a module, the composite `bttv.o` target is formed from every file listed in `bttv-objs`. If `DVB_BT8XX` is enabled, the standalone DVB support objects in this directory are built as well.

The include path flags are unconditional for this directory, so all compiled objects here can include DVB frontend and tuner headers without relative path gymnastics.

## Dependencies

This file depends on Kconfig symbols defined in the sibling `Kconfig`. The composite object list assumes the presence of several local implementation files outside this work item, including `bttv-driver.c`, `bttv-if.c`, `bttv-risc.c`, `bttv-vbi.c`, `bttv-i2c.c`, `bttv-gpio.c`, and `bttv-input.c`. From the listed subset, it directly includes `bttv-cards.o`, `bttv-audio-hook.o`, `btcx-risc.o`, and `bt878.o`.

## Integration Points

The Makefile is the build glue tying source-level helper files to user-visible modules. `bttv-audio-hook.c` and `bttv-cards.c` become part of the `bttv` module, so their non-static symbols are available inside that composite link. `btcx-risc.c` also joins `bttv` and exports RISC-memory helpers. `bt878.c` is built under `CONFIG_DVB_BT8XX`, matching the DVB Kconfig option.

## Risks

- Removing an object from `bttv-objs` can cause internal link failures or missing runtime board behavior even if individual files still compile.
- Include paths are broad and shared across the directory; header name collisions or dependency changes in frontend/tuner directories can affect multiple objects.
- The DVB object list assumes `VIDEO_BT848` dependencies from Kconfig; bypassing Kconfig or building objects manually may expose missing symbol dependencies.

## Test/Build Signals

Primary signals are successful kernel builds for `CONFIG_VIDEO_BT848=y/m` and `CONFIG_DVB_BT8XX=y/m`. Link-time signals are especially important because `bttv.o` is a composite object with cross-file references among card metadata, GPIO helpers, audio hooks, RISC helpers, and core driver code.
