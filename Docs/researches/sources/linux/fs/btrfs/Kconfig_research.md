# Research: sources/linux/fs/btrfs/Kconfig

## Purpose
This Kconfig file defines the user-visible configuration switches for Btrfs filesystem support and related developer/debug/experimental features. It controls whether Btrfs is built, which supporting subsystems are selected, and which optional objects in the Makefile become eligible.

## Important APIs/Data Structures
- `config BTRFS_FS` is the main tristate option and selects core dependencies such as compression libraries, checksum/hash helpers, iomap, RAID6/XOR support, and `BLK_CGROUP_PUNT_BIO`.
- `config BTRFS_FS_POSIX_ACL` enables Btrfs ACL support and selects `FS_POSIX_ACL`.
- `config BTRFS_FS_RUN_SANITY_TESTS` enables module-load sanity tests.
- `config BTRFS_DEBUG` enables debug support and optionally selects `REF_TRACKER`.
- `config BTRFS_ASSERT` enables runtime assertions.
- `config BTRFS_EXPERIMENTAL` gates explicitly unstable feature sets.

## Control Flow
Kconfig does not execute runtime control flow; its logic is dependency and selection flow. Enabling `BTRFS_FS` pulls in required crypto, compression, checksum, iomap, and RAID helpers, provided `PAGE_SIZE_LESS_THAN_256KB` is satisfied. Dependent options become visible only after the main filesystem option is enabled.

## Dependencies
The main filesystem depends on `PAGE_SIZE_LESS_THAN_256KB`. Optional ACL support depends on `BTRFS_FS` and selects `FS_POSIX_ACL`. Debug support depends on `BTRFS_FS` and conditionally selects `REF_TRACKER` when stack traces are supported.

## Integration Points
The options map directly into `fs/btrfs/Makefile` object selection: `CONFIG_BTRFS_FS` builds `btrfs.o`, `CONFIG_BTRFS_FS_POSIX_ACL` adds `acl.o`, `CONFIG_BTRFS_DEBUG` adds debug objects, and `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` adds test objects. The experimental option is an umbrella gate for feature checks elsewhere in the Btrfs source tree.

## Risks
- Incorrect dependency declarations can create link failures or expose options without required infrastructure.
- The sanity-test option runs tests at module load time and is intended for developers, not general deployments.
- Debug/assert/experimental options can change performance, panic behavior, and user-visible feature availability.
- The main page-size dependency prevents unsupported large-page configurations; weakening it would risk runtime incompatibility.

## Test/Build Signals
Useful signals include menuconfig visibility checks, allmodconfig/allyesconfig builds, module and built-in Btrfs builds, ACL-enabled and ACL-disabled builds, sanity-test object inclusion, and ensuring debug/experimental options do not accidentally become defaults.
