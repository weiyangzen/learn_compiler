# Research: sources/linux/drivers/virt/coco/efi_secret/efi_secret.c

## Purpose
Exposes the EFI confidential-computing secret area as read/delete files in securityfs under `secrets/coco`. Deleting a file wipes the corresponding secret in guest memory and marks its GUID as null.

## Important APIs/Data Structures
Important structures are `struct efi_secret`, `struct secret_header`, and `struct secret_entry`. Main functions are `efi_secret_map_area()`, `efi_secret_securityfs_setup()`, `efi_secret_unlink()`, `wipe_memory()`, `efi_secret_probe()`, and `efi_secret_remove()`. It limits files with `EFI_SECRET_NUM_FILES`.

## Control Flow
Probe maps the EFI `coco_secret` config entry, validates base/size, maps the secret area encrypted, then parses the secret table header and entries. For each non-null GUID entry, it creates a securityfs file named by GUID that reads the entry data. Unlink zeroes the secret data, flushes cache on x86, nulls the GUID, clears inode private data, and performs `simple_unlink()`.

## Dependencies
Depends on EFI CoCo secret metadata, `memremap()`, `ioremap_encrypted()`, securityfs, seq_file helpers, cache flush support on x86, and the platform driver named `efi_secret`.

## Integration Points
Firmware or EFI discovery supplies `efi.coco_secret`. Userspace reads secrets via securityfs and can delete entries to wipe them. The platform bus binds through `MODULE_ALIAS("platform:efi_secret")`.

## Risks
Parser correctness is security-sensitive: corrupted lengths can otherwise walk outside the mapped secret area. Securityfs teardown removes only the stored top-level `secrets` dentry, so correct recursive removal behavior is assumed. Secrets remain readable until deleted; permissions are `0440` and depend on securityfs policy.

## Test/Build Signals
Tests should cover absent EFI secret address, invalid base/size, wrong table GUID as non-error `-ENODEV`, malformed lengths, maximum entry count, successful read, delete/wipe behavior, and probe/remove unmapping.
