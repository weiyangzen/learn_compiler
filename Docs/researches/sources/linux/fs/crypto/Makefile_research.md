# Research: sources/linux/fs/crypto/Makefile

## Purpose
This Makefile defines the fscrypt object composition.

## Important APIs/Data Structures
- `obj-$(CONFIG_FS_ENCRYPTION) += fscrypto.o` builds fscrypt when enabled.
- `fscrypto-y` includes core crypto, filename, HKDF, hooks, keyring, key setup, and policy objects.
- `fscrypto-$(CONFIG_BLOCK) += bio.o` adds block I/O helpers.
- `fscrypto-$(CONFIG_FS_ENCRYPTION_INLINE_CRYPT) += inline_crypt.o` adds inline crypto integration.

## Control Flow
There is no runtime control flow. Kbuild links the selected objects into `fscrypto.o`.

## Dependencies
The object list depends on Kconfig symbols for fscrypt, block support, and inline crypto. Core algorithms and key dependencies are selected by Kconfig.

## Integration Points
This file shows the boundary between common fscrypt functionality, block-device-specific helpers, and inline-crypto-specific helpers.

## Risks
Adding new exported fscrypt helpers requires updating this list or the code will not link. Conditional inclusion matters: code using `bio.o` helpers must only be reachable with block support.

## Test/Build Signals
Build with `CONFIG_FS_ENCRYPTION=y/m`, with and without `CONFIG_BLOCK`, and with inline crypto. Link failures or missing exports indicate object-list drift.
