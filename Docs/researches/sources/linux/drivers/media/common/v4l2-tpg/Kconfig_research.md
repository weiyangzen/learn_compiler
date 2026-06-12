# Research: sources/linux/drivers/media/common/v4l2-tpg/Kconfig

## Purpose
This Kconfig fragment defines the `VIDEO_V4L2_TPG` build symbol for the V4L2 test pattern generator common library.

## Important APIs/Data Structures
The only symbol is `config VIDEO_V4L2_TPG`, declared as `tristate`. It has no prompt in this file, so it is selected or depended on by other media drivers rather than being directly user-visible here.

## Control Flow
Kconfig evaluation makes `VIDEO_V4L2_TPG` available as built-in, module, or disabled. The corresponding Makefile uses the symbol to decide whether to build `v4l2-tpg.o`.

## Dependencies
This fragment has no explicit `depends on` or `select` lines. It depends on inclusion from the broader media common Kconfig hierarchy.

## Integration Points
Drivers that need V4L2 test-pattern generation select or depend on `VIDEO_V4L2_TPG`, and `sources/linux/drivers/media/common/v4l2-tpg/Makefile` consumes the symbol to build the helper object from its core and color sources.

## Risks
Because the symbol is promptless and dependency-free in this fragment, dependency correctness must be maintained by selecting drivers or parent Kconfig files. Misuse can build the helper without required consumers or fail to build it when a driver references its symbols.

## Test/Build Signals
Build signals include `.config` containing `CONFIG_VIDEO_V4L2_TPG=m` or `=y` when selected and the Makefile emitting `v4l2-tpg.o`. Disabled builds should not compile the helper and should have no unresolved references from drivers.
