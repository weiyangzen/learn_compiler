# Research: sources/linux/fs/ecryptfs/Kconfig

## Purpose
This Kconfig file defines configuration switches for the eCryptfs encrypted filesystem layer and its optional userspace messaging support.

## Important APIs/Data Structures
`CONFIG_ECRYPT_FS` is a tristate option depending on `KEYS`, `CRYPTO`, and compatible `ENCRYPTED_KEYS` state. It selects ECB, CBC, MD5 library crypto support. `CONFIG_ECRYPT_FS_MESSAGING` is a bool depending on eCryptfs and enables `/dev/ecryptfs` messaging for userspace key wrapping/unwrapping.

## Control Flow
Kconfig evaluates dependencies to decide whether eCryptfs can be built in, built as a module, or disabled. If eCryptfs is enabled, the messaging option can additionally include notification/device support.

## Dependencies
The options depend on kernel key retention and crypto framework support. Messaging depends on the base eCryptfs option.

## Integration Points
The eCryptfs Makefile consumes these symbols to include `ecryptfs.o` and optionally messaging/miscdev objects. The help text points users to filesystem documentation and userspace components.

## Risks
Changing selected crypto algorithms or dependencies can break mount-time encryption support or allow invalid build configurations. Messaging changes alter the userspace ABI surface used by ecryptfsd-style tools.

## Test/Build Signals
Build signals include `CONFIG_ECRYPT_FS=y/m` producing the eCryptfs object and `CONFIG_ECRYPT_FS_MESSAGING=y` adding messaging support. Configuration tests should verify dependency visibility with `KEYS`, `CRYPTO`, and `ENCRYPTED_KEYS` combinations.
