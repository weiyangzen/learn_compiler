# Research: sources/linux/fs/ext4/Kconfig

## Purpose
This Kconfig file declares ext4 filesystem build options and feature gates. It controls whether ext4 is built, whether the ext4 driver can service ext2 mounts, and whether POSIX ACLs, security labels, debugging, and KUnit tests are enabled.

## Important APIs and Data Structures
- `config EXT4_FS` is the main tristate option that builds the ext4 driver and selects core dependencies such as buffer heads, JBD2, CRC support, iomap, and encryption algorithms when filesystem encryption is enabled.
- `config EXT4_USE_FOR_EXT2` allows ext4 to mount ext2 filesystems when the native ext2 driver is disabled.
- `config EXT4_FS_POSIX_ACL` selects `FS_POSIX_ACL`.
- `config EXT4_FS_SECURITY` enables security-label xattr support.
- `config EXT4_DEBUG` enables runtime debug messages.
- `config EXT4_KUNIT_TESTS` builds ext4 KUnit tests when KUnit is available.

## Control Flow
Kconfig evaluation determines which preprocessor symbols and object-list fragments are active. The selected symbols feed the ext4 Makefile and conditional code in files such as `acl.c`, `crypto.c`, and xattr handlers.

## Dependencies
The file depends on kernel configuration symbols such as `BUFFER_HEAD`, `JBD2`, `CRC16`, `CRC32`, `FS_IOMAP`, `FS_ENCRYPTION`, `FS_POSIX_ACL`, `KUNIT`, and `KUNIT_ALL_TESTS`. It also coordinates with the ext2 driver through `EXT2_FS=n` for `EXT4_USE_FOR_EXT2`.

## Integration Points
The Makefile consumes these symbols to decide whether to compile `acl.o`, `crypto.o`, `xattr_security.o`, and `ext4-test.o`. The wider kernel build uses `EXT4_FS` to expose ext4 as built-in or module support.

## Risks
Configuration dependencies define legal feature combinations; incorrect dependencies could produce unresolved symbols or hidden runtime features. `EXT4_USE_FOR_EXT2` affects filesystem driver selection and can change how ext2 images are mounted when `EXT2_FS` is absent.

## Test and Build Signals
Build matrix signals include ext4 built-in, ext4 as module, ACL enabled/disabled, security labels enabled/disabled, encryption enabled/disabled, and KUnit tests enabled. A useful runtime signal is that the `ext4` module loads and, when configured, can mount ext2/ext3/ext4-compatible filesystems.
