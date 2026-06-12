# Research: sources/linux/drivers/s390/crypto/pkey_api.c

## Purpose
`pkey_api.c` implements the `/dev/pkey` misc-device API and an in-kernel `pkey_key2protkey()` helper. It converts user ioctl payloads into pkey handler operations for generating secure/protected keys, converting clear or secure keys, verifying keys, and querying APQNs.

## Important APIs/Data Structures
The exported in-kernel API is `pkey_key2protkey()`. User-facing ioctl handlers include `pkey_ioctl_genseck()`, `pkey_ioctl_clr2seck()`, `pkey_ioctl_sec2protk()`, `pkey_ioctl_clr2protk()`, `pkey_ioctl_verifykey()`, newer `*2` variants, APQN lookup handlers, and `pkey_ioctl_kblob2protk3()`. The file defines `pkey_fops`, `pkey_dev`, `pkey_api_init()`, and `pkey_api_exit()`.

## Control Flow
Most ioctls copy a fixed control structure from userspace, optionally copy key/APQN buffers, call a `pkey_handler_*` dispatch function, copy results back, and wipe sensitive stack or heap buffers. `key2protkey()` first tries direct handler conversion, then slowpath conversion. The in-kernel helper requests handler modules and retries when no handler is initially available.

## Dependencies
The file depends on Linux miscdevice/usercopy/slab APIs, pkey base dispatch functions, pkey UAPI structures, and CCA/zcrypt headers for legacy secure-key structures and constants.

## Integration Points
`pkey_base.c` calls `pkey_api_init()` during module init. Handler implementations such as `pkey_cca.c` perform the actual crypto-card work behind the dispatch calls. Sysfs groups are provided externally through `pkey_attr_groups`.

## Risks
User-provided lengths and pointers are central risk points; helper functions bound key blobs to `MINKEYBLOBBUFSIZE..KEYBLOBBUFSIZE`. Sensitive key material is generally cleared with `memzero_explicit()` or freed with `kfree_sensitive()`. Some legacy ioctls assume AES-only CCA semantics.

## Test/Build Signals
Signals include `/dev/pkey` registration, ioctl command dispatch returning expected `-ENOTTY` for unknown commands, valid copy-to/from-user error handling, secure wiping paths, and successful conversion/verification when a handler is registered.
