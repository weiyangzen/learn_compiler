# Research: sources/linux/drivers/media/pci/cx23885/Makefile

## Purpose
Defines the object composition and include flags for the cx23885 driver and optional Altera CI module.

## Important APIs/Data Structures
`cx23885-objs` lists the component objects linked into `cx23885.o`, including cards, video, VBI, core, I2C, DVB, encoder, ioctl, IR, AV, input, netup, cimax2, f300, and ALSA objects. `obj-$(CONFIG_VIDEO_CX23885)` and `obj-$(CONFIG_MEDIA_ALTERA_CI)` control module inclusion.

## Control Flow
Kbuild expands the object lists according to Kconfig symbols and applies tuner/frontend include paths via `ccflags-y`.

## Dependencies
Depends on Kbuild, `CONFIG_VIDEO_CX23885`, `CONFIG_MEDIA_ALTERA_CI`, and source tree include directories for tuners and DVB frontends.

## Integration Points
Connects all listed cx23885 source files into the main module, while building `altera-ci.c` as a separate module when configured.

## Risks
Object ordering can matter for link-time symbol resolution and initialization assumptions. Removing an object from `cx23885-objs` can break references that are only conditionally used by board setup paths.

## Test/Build Signals
The primary signal is successful kernel/module build for `cx23885.o` and, when enabled, `altera-ci.o`. Missing include paths or object entries show up as compile/link errors.
