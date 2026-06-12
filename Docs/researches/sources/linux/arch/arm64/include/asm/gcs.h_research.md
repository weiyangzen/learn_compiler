# Research: sources/linux/arch/arm64/include/asm/gcs.h

## Purpose
Provides arm64 guarded control stack (GCS) primitives for manipulating shadow-stack state in the kernel and userspace when the feature is available.

## Important APIs/Data Structures
- Structs: `kernel_clone_args`, `ksignal`.
- Functions and entry points: `gcsb_dsync`, `gcsstr`, `gcsss1`, `gcsss2`, `task_gcs_el0_enabled`, `gcs_check_locked`, `gcssttr`, `put_user_gcs`, ....
- Important macros/constants: `__ASM_GCS_H`, `PR_SHADOW_STACK_SUPPORTED_STATUS_MASK`.

## Control Flow
The header exposes both low-level instructions (`gcsb_dsync`, `gcsstr`, `gcsss1`, `gcsss2`) and higher-level task or userspace operations such as pushing/popping shadow-stack entries, checking lock state, and allocating per-thread GCS storage. Most functions compile away when GCS support is absent.

## Dependencies
- Direct header dependencies: `<asm/types.h>`, `<asm/uaccess.h>`.
- Configuration gates visible in this file: `CONFIG_ARM64_GCS`.

## Integration Points
Touches task setup, signal handling, trap handling for GCS faults, and user access paths that must write or read guarded shadow-stack memory.

## Risks
GCS is a control-flow integrity feature; mistakes here directly undermine its correctness or break return-path handling.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_GCS`, so meaningful coverage depends on building the relevant arm64 configurations.
