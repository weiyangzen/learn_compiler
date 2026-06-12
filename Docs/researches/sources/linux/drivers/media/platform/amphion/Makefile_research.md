# Research: sources/linux/drivers/media/platform/amphion/Makefile

## Purpose

This Makefile defines the object composition for the NXP Amphion VPU driver. It aggregates core VPU infrastructure, mailbox/messaging/RPC layers, SoC support, encoder/decoder engines, color helpers, and debug support into the `amphion-vpu` driver selected by `CONFIG_VIDEO_AMPHION_VPU`.

## Important APIs/Data Structures

- `amphion-vpu-objs` lists all component objects: `vpu_drv.o`, `vpu_core.o`, `vpu_mbox.o`, `vpu_v4l2.o`, `vpu_helpers.o`, `vpu_cmds.o`, `vpu_msgs.o`, `vpu_rpc.o`, `vpu_imx8q.o`, `vpu_windsor.o`, `vpu_malone.o`, `vpu_color.o`, `vdec.o`, `venc.o`, and `vpu_dbg.o`.
- `obj-$(CONFIG_VIDEO_AMPHION_VPU) += amphion-vpu.o` links that composite object into the build when enabled.
- The SPDX tag is GPL-2.0.

## Control Flow

- Kbuild compiles each listed component object and links them into `amphion-vpu.o`.
- The composite object is included as built-in or module output according to `CONFIG_VIDEO_AMPHION_VPU`.
- Disabled configuration omits the entire composite driver from the build.

## Dependencies

- Depends on `VIDEO_AMPHION_VPU` from the local Kconfig.
- Component names imply dependencies on V4L2 mem2mem, mailbox messaging, VPU firmware command/RPC protocols, SoC-specific IMX8Q support, encoder/decoder code, and debug helpers.
- Relies on standard Kbuild composite-object rules.

## Integration Points

- Integrates the Amphion codec driver into the media platform build as one logical module/object.
- Separates implementation into functional layers: driver/core, mailbox/messages/RPC/commands, V4L2 integration, SoC support, Windsor encoder, Malone decoder, VDEC/VENC frontends, color conversion, and debug.
- Pairs with Kconfig dependencies selecting media-controller, V4L2 mem2mem, and vb2 allocators.

## Risks

- The build list is all-or-nothing; a compile error in any component prevents the whole Amphion driver from building.
- Adding a new source file requires updating `amphion-vpu-objs`, or code may compile locally but not link into the driver.
- The Makefile does not express per-SoC or per-codec optionality, so conditional functionality must be handled in C code or future Kbuild changes.

## Test/Build Signals

- Build signal: enabling `CONFIG_VIDEO_AMPHION_VPU` should compile every object in `amphion-vpu-objs` and link `amphion-vpu.o`.
- Module signal: with `m`, the module should contain both encoder and decoder support objects plus shared VPU infrastructure.
- Link signal: unresolved symbols between listed objects indicate missing objects or stale internal APIs.
