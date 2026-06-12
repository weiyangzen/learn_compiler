# Research: sources/linux/fs/ext4/Makefile

## Purpose
This Makefile defines the ext4 object composition for the kernel build. It collects the core ext4 implementation files into `ext4.o` and conditionally adds optional ACL, security-label, verity, encryption, and KUnit test objects.

## Important APIs and Data Structures
- `obj-$(CONFIG_EXT4_FS) += ext4.o` builds ext4 when selected.
- `ext4-y` lists core implementation objects, including allocation, bitmap, validity, directory, journaling, extents, inode, ioctl, mballoc, resize, superblock, symlink, xattr, fast commit, and orphan handling.
- `ext4-$(CONFIG_EXT4_FS_POSIX_ACL) += acl.o` conditionally adds ACL support.
- `ext4-$(CONFIG_EXT4_FS_SECURITY) += xattr_security.o` conditionally adds security-label support.
- `ext4-$(CONFIG_FS_VERITY) += verity.o` and `ext4-$(CONFIG_FS_ENCRYPTION) += crypto.o` add optional integrity and encryption integration.
- `obj-$(CONFIG_EXT4_KUNIT_TESTS) += ext4-test.o` builds KUnit tests from the listed test objects.

## Control Flow
The kernel build system expands the object variables based on configuration symbols. Linked object membership determines which ext4 APIs and feature hooks are present in the final built-in image or module.

## Dependencies
This file depends on Kbuild variable conventions and on the Kconfig symbols declared in `Kconfig` and elsewhere. It assumes every listed object has matching source and exported/internal symbols that satisfy the combined build.

## Integration Points
The Makefile is the build integration point for every source file in this work item. It ensures `balloc.o`, `bitmap.o`, `block_validity.o`, and `dir.o` are always part of ext4, while `acl.o` and `crypto.o` depend on selected features.

## Risks
Missing an object from `ext4-y` can create link failures or runtime-disabled behavior. Adding feature objects without matching Kconfig dependencies can expose undefined references, especially for encryption, verity, ACL, and security-label helpers.

## Test and Build Signals
Successful kernel builds across key configurations are the main signal. `CONFIG_EXT4_KUNIT_TESTS` should produce `ext4-test.o`, while toggling ACL/security/encryption/verity should visibly add or remove the corresponding objects from the build.
