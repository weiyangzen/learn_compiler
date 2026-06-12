# Research: sources/linux/security/ipe/hooks.c
## Purpose
This file implements IPE's LSM hook callbacks and trust-provider blob update hooks.

## Important APIs/Data Structures
- Access hooks cover `bprm_check_security`, `bprm_creds_for_exec`, executable `mmap`, executable `mprotect`, `kernel_read_file`, and `kernel_load_data`.
- `ipe_unpack_initramfs()` marks the current root superblock as initramfs-originated.
- `ipe_bdev_setintegrity()` stores dm-verity root hash/signature state in block-device blobs.
- `ipe_inode_setintegrity()` stores fs-verity builtin-signature state in inode blobs.
- `ipe_bdev_free_security()` frees stored dm-verity digest data.

## Control Flow
Each access hook maps kernel operation IDs to IPE operation enums, builds an evaluation context, and calls `ipe_evaluate_event()`. Non-executable mmap/mprotect operations return success. Integrity setter hooks update IPE LSM blobs when dm-verity or fs-verity reports trust data.

## Dependencies
The file depends on Linux LSM hook types, binprm, mm, kernel read/load IDs, block device and inode integrity APIs, IPE blob accessors, evaluator APIs, and digest helpers.

## Integration Points
`ipe.c` registers these functions in the LSM hook list. `eval.c` consumes the context and blob data that hooks populate. Dm-verity and fs-verity code paths provide integrity data via `bdev_setintegrity` and `inode_setintegrity` hooks.

## Risks
Operation mapping must stay aligned with policy parser/audit operation enums. Unknown kernel read/load IDs warn and evaluate as `IPE_OP_INVALID`, falling back to global policy defaults. Blob data ownership for root hashes must be replaced and freed correctly.

## Test/Build Signals
Signals include exec denials through binprm/mmap/mprotect, firmware/module/kexec/policy/X.509 kernel-read decisions, initramfs marking, dm-verity root hash matching, signed dm-verity flags, fs-verity signature flags, and correct cleanup of block-device digest state.
