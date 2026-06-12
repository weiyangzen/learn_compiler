# Research: sources/linux/drivers/firmware/efi/capsule.c

## Purpose
This file provides the core EFI capsule update implementation. It checks firmware support for a capsule, builds EFI block-descriptor scatter/gather lists for capsule pages, calls the `UpdateCapsule()` runtime service, records pending reset requirements, and blocks new capsules during reboot.

## Important APIs/Data Structures
Exported APIs are `efi_capsule_pending()`, `efi_capsule_supported()`, and `efi_capsule_update()`. Important state includes `capsule_pending`, `stop_capsules`, `efi_reset_type`, and `capsule_mutex`. `efi_capsule_block_desc_t` describes each physical data block plus continuation pointers.

## Control Flow
`efi_capsule_supported()` masks unsupported flags, calls `QueryCapsuleCapabilities()`, and checks maximum capsule size. `efi_capsule_update()` validates support, allocates descriptor pages, fills descriptor entries from capsule data page physical addresses, flushes cache ranges on ARM-family systems, then calls `efi_capsule_update_locked()` under `capsule_mutex`. The locked function rejects reset-type conflicts and reboot races before invoking `efi.update_capsule()`.

## Dependencies
The file depends on EFI runtime function pointers, EFI status conversion, page allocation/mapping, architecture cache maintenance for capsule descriptors, reboot notifier infrastructure, and the capsule loader or other capsule clients.

## Integration Points
`capsule-loader.c` is the primary userspace-facing caller. Platform reboot paths can call `efi_capsule_pending()` to choose the required EFI reset type. `core_initcall(capsule_reboot_register)` installs a reboot notifier to stop racing updates.

## Risks
Pending capsules may require a specific reset type and conflict with later capsules. `efi_capsule_pending()` is intentionally racy outside reboot paths. Descriptor pages are firmware-visible and must not be freed after successful submission. Unsupported flags such as initiate-reset are rejected because the kernel cannot safely prepare an immediate firmware reset from that path.

## Test/Build Signals
Build is selected when capsule support is needed by `CONFIG_EFI_CAPSULE_LOADER`. Runtime signals include successful `QueryCapsuleCapabilities()`, correct `UpdateCapsule()` return conversion, stable pending state, and reboot notifier behavior under concurrent update/reboot tests.
