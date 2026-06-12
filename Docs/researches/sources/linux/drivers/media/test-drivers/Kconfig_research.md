# Research: sources/linux/drivers/media/test-drivers/Kconfig

## Purpose

This Kconfig file defines the top-level menu structure for media test drivers. It separates V4L-oriented virtual/test video drivers from DVB-oriented virtual/test drivers and sources the per-driver Kconfig files that provide individual module symbols.

## Important APIs/Data Structures

- `menuconfig V4L_TEST_DRIVERS` gates video test drivers and depends on `VIDEO_DEV`.
- `config VIDEO_VIM2M` defines the virtual memory-to-memory driver and selects `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, and `MEDIA_CONTROLLER`.
- `menuconfig DVB_TEST_DRIVERS` gates DVB test drivers and depends on `DVB_CORE`, `MEDIA_SUPPORT`, and `I2C`.
- `source` directives include `vicodec`, `vimc`, `vivid`, `visl`, and `vidtv` Kconfig fragments.

## Control Flow

- If `V4L_TEST_DRIVERS` is enabled, the file exposes `VIDEO_VIM2M` and sources the V4L test-driver submenus.
- If `DVB_TEST_DRIVERS` is enabled, it sources the vidtv Kconfig entry.
- Symbols selected here feed the sibling Makefile, where `CONFIG_VIDEO_*` and `CONFIG_DVB_*` decide which objects/directories are compiled.

## Dependencies

- Depends on the broader media Kconfig context where `VIDEO_DEV`, `DVB_CORE`, `MEDIA_SUPPORT`, and `I2C` are defined.
- Delegates individual driver dependencies to the sourced Kconfig files.

## Integration Points

- Kernel configuration frontends present these menus under media driver configuration.
- `drivers/media/test-drivers/Makefile` consumes the symbols defined or sourced here.
- The sourced vicodec and vidtv files cover two of the work item's main driver families.

## Risks

- Disabling either top-level menu hides all child drivers even if their individual dependencies are met.
- `VIDEO_VIM2M` directly selects shared media subsystems, so dependency changes must remain consistent with its implementation.
- Adding new test drivers requires updating both this Kconfig and the Makefile, preferably in the same symbol-sorted order.

## Test/Build Signals

- `make menuconfig` or `scripts/config` should show `V4L test drivers` only when `VIDEO_DEV=y/m` is available and `DVB test drivers` only when DVB, media, and I2C dependencies are available.
- Build signal is that enabled symbols produce the expected objects through `drivers/media/test-drivers/Makefile`.
