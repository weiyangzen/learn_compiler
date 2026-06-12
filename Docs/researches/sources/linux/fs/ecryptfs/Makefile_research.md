# Research: sources/linux/fs/ecryptfs/Makefile

## Purpose
This Makefile defines the eCryptfs kbuild object composition.

## Important APIs/Data Structures
`obj-$(CONFIG_ECRYPT_FS) += ecryptfs.o` builds the filesystem object when enabled. `ecryptfs-y` lists core objects: dentry, file, inode, main, super, mmap, read/write, crypto, keystore, kthread, and debug. `ecryptfs-$(CONFIG_ECRYPT_FS_MESSAGING)` conditionally adds `messaging.o` and `miscdev.o`.

## Control Flow
Kbuild includes the base object list whenever eCryptfs is enabled. It appends messaging objects only when the messaging Kconfig symbol is true.

## Dependencies
It depends on `CONFIG_ECRYPT_FS` and `CONFIG_ECRYPT_FS_MESSAGING` from the adjacent Kconfig file and on all listed source files existing in the eCryptfs directory.

## Integration Points
The Makefile integrates eCryptfs into the kernel filesystem build and packages multiple implementation files into one module or built-in object named `ecryptfs`.

## Risks
Object list drift can omit required functionality or include messaging code without its Kconfig dependency. Ordering is mostly link-order related, but missing core files will break module construction.

## Test/Build Signals
Build signals include `ecryptfs.o` being produced for built-in or module configurations, and `messaging.o`/`miscdev.o` appearing only when `CONFIG_ECRYPT_FS_MESSAGING=y`.
