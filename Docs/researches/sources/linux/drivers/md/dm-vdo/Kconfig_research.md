# Research: sources/linux/drivers/md/dm-vdo/Kconfig

## Purpose

This file adds the Kconfig option for the Device Mapper VDO target, which provides deduplication, compression, and thin-provisioning behavior as a DM target.

## Important APIs/Data Structures

- `config DM_VDO` declares a tristate option named `VDO: deduplication and compression target`.
- The option depends on `64BIT` and `BLK_DEV_DM`.
- It selects `DM_BUFIO`, `LZ4_COMPRESS`, `LZ4_DECOMPRESS`, and `MIN_HEAP`.
- Help text documents that module builds produce a module named `dm-vdo` and recommends `N` when unsure.

## Control Flow

- During kernel configuration, `DM_VDO=y` builds VDO into the kernel, `DM_VDO=m` builds it as a module, and `DM_VDO=n` excludes it.
- Dependency checks hide or prevent enabling VDO unless the build is 64-bit and Device Mapper block-device support is enabled.
- Selected symbols pull in buffer I/O, LZ4 compression/decompression, and heap support needed by the objects listed in the VDO Makefile.

## Dependencies

- Device Mapper core through `BLK_DEV_DM`.
- 64-bit architecture support.
- Kernel library/config symbols for `DM_BUFIO`, `LZ4_COMPRESS`, `LZ4_DECOMPRESS`, and `MIN_HEAP`.
- The build rules in `dm-vdo/Makefile`, which consume `CONFIG_DM_VDO`.

## Integration Points

- This option controls whether `obj-$(CONFIG_DM_VDO) += dm-vdo.o` in the Makefile contributes VDO objects to the build.
- It is the user-visible configuration switch for the VDO DM target and must stay aligned with VDO source dependencies.

## Risks

- Missing a selected dependency would allow compile or link failures in VDO source files.
- Overly broad dependency selection can force extra code into kernels that enable VDO.
- Because VDO is restricted to 64-bit builds, tests on 32-bit configurations should verify the option remains unavailable.

## Test/Build Signals

- Build signal: `CONFIG_DM_VDO=m` should produce `dm-vdo.ko`; `CONFIG_DM_VDO=y` should link VDO objects into the kernel image.
- Configuration signal: the option should be unavailable without `BLK_DEV_DM` or on non-64-bit builds.
- Dependency signal: enabling VDO should automatically enable the selected DM bufio, LZ4, and min-heap support needed by the object list.
