# Research: sources/linux/drivers/media/platform/qcom/venus/Makefile

## Purpose
This Makefile defines the object composition for the Venus core, decoder, and encoder driver modules under `CONFIG_VIDEO_QCOM_VENUS`.

## Important APIs/Data Structures
The build variables are `venus-core-objs`, `venus-dec-objs`, `venus-enc-objs`, and three `obj-$(CONFIG_VIDEO_QCOM_VENUS)` lines. `venus-core-objs` includes the core/HFI/firmware/debugfs/platform/PM pieces, while decoder and encoder objects are split into `vdec*` and `venc*` units.

## Control Flow
There is no runtime control flow. Kbuild links the listed objects into module units when the Kconfig symbol is enabled.

## Dependencies
The object list assumes the corresponding source files exist and that shared symbols exported from core/helper/HFI files satisfy decoder and encoder references.

## Integration Points
The Makefile is the bridge between Kconfig and the implementation files. It places `core.o`, `helpers.o`, `firmware.o`, `hfi.o`, `hfi_cmds.o`, `hfi_msgs.o`, and `dbgfs.o` into `venus-core`, which decoder and encoder modules depend on at link/load time.

## Risks
Missing an object from `venus-core-objs` can produce unresolved symbols or runtime missing functionality. Adding object files in the wrong module can create load-order or symbol export problems. A trailing continuation style must remain valid for Kbuild parsing.

## Test/Build Signals
The primary signal is a clean kernel build for `CONFIG_VIDEO_QCOM_VENUS=y` and `=m`. Link errors identify missing source dependencies; module load errors identify bad symbol ownership between core, decoder, and encoder pieces.
