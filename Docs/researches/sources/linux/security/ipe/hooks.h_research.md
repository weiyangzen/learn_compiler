# Research: sources/linux/security/ipe/hooks.h
## Purpose
This header defines IPE hook type IDs and declares LSM hook callback functions.

## Important APIs/Data Structures
- `enum ipe_hook_type` names audit-visible hook origins.
- Declares access hooks for binprm, mmap, mprotect, kernel read, kernel load, and initramfs population.
- Conditionally declares dm-verity and fs-verity integrity blob hooks.

## Control Flow
No executable control flow is present.

## Dependencies
It depends on Linux fs, binprm, security, block, and fs-verity types.

## Integration Points
`ipe.c` registers these hooks, `eval.h` stores hook IDs in evaluation contexts, and `audit.c` prints hook names based on enum order.

## Risks
Enum ordering must stay synchronized with `audit_hook_names[]`. New hooks require updates in hook implementation, registration, context construction, and audit naming.

## Test/Build Signals
Build coverage under optional provider configurations validates declarations. Runtime audit records should show the expected hook names.
