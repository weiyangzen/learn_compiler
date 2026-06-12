# Research: sources/linux/security/ipe/eval.h
## Purpose
This header defines IPE evaluation context structures, LSM blob payloads, match classifications, global evaluator state declarations, and evaluator APIs.

## Important APIs/Data Structures
- `struct ipe_superblock` stores initramfs provenance.
- `struct ipe_bdev` stores dm-verity root hash and optional signature state.
- `struct ipe_inode` stores optional fs-verity builtin-signature state.
- `struct ipe_eval_ctx` carries operation, hook, file, and trust-provider context.
- `enum ipe_match` identifies whether a decision came from a rule, operation default, or global default.

## Control Flow
No executable control flow is present. Conditional fields mirror Kconfig-selected providers.

## Dependencies
The header depends on file/inode types, IPE policy enums, and hook enums.

## Integration Points
`ipe.c` sizes LSM blobs using these structures. `hooks.c` populates blob data and builds contexts. `eval.c` consumes contexts. `audit.c` reports match type and context.

## Risks
Conditional struct layout must match LSM blob sizing and accessor functions. Adding a trust provider requires updating this header, blob sizes, hooks, evaluator property logic, parser tokens, and audit strings.

## Test/Build Signals
Build matrix coverage with each provider enabled/disabled validates conditional fields. Runtime signals include correct context population from superblock, block device, and inode blobs.
