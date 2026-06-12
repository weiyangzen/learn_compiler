# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_uc_fw.h

## Purpose
`intel_uc_fw.h` defines the shared firmware state model and public interface for i915 microcontroller firmware. It documents the firmware lifecycle from uninitialized through selected, fetched, loadable, transferred, and running states.

## Important APIs and Data Structures
Key types are `enum intel_uc_fw_status`, `enum intel_uc_fw_type`, `struct intel_uc_fw_ver`, `struct intel_uc_fw_file`, and `struct intel_uc_fw`. `struct intel_uc_fw` carries firmware type, status, wanted and selected file metadata, override state, GEM object, GGTT mapping resource, RSA VMA, image sizes, DMA offset, and GSC-header flag. Inline helpers translate status/type to strings or errors and answer state predicates such as `intel_uc_fw_is_enabled()`, `intel_uc_fw_is_available()`, `intel_uc_fw_is_loadable()`, `intel_uc_fw_is_loaded()`, and `intel_uc_fw_is_running()`. The header declares all exported lifecycle functions implemented in `intel_uc_fw.c`.

## Control Flow
Callers initialize firmware via `intel_uc_fw_init_early()`, fetch it with `intel_uc_fw_fetch()`, prepare pinned resources with `intel_uc_fw_init()`, upload with `intel_uc_fw_upload()`, and later clean resource mappings or fetched objects with `intel_uc_fw_fini()` and `intel_uc_fw_cleanup_fetch()`. The status helpers enforce that checks are not performed while the object is still `UNINITIALIZED`. `intel_uc_fw_sanitize()` rolls loaded states back to `LOADABLE` after reset-like events.

## Dependencies
The header depends on Linux size/type definitions, `intel_uc_fw_abi.h` for CSS header sizing, GEM object and VMA declarations, and i915 device-info types. It does not own platform policy; that is implemented by the source file.

## Integration Points
GuC, HuC, and GSC code embed this structure and use the inline predicates to gate submission, authentication, debug reporting, and cleanup. The `INTEL_UC_RSVD_GGTT_PER_FW` constant is shared with GGTT mapping code. Debug builds can route `intel_uc_fw_change_status()` through a logging implementation.

## Risks
The status enum encodes both order and meaning, so predicate comparisons rely on enum ordering. Accidental writes are discouraged by exposing `status` as const in a union, but code can still write through `__status`. Upload-size helpers assume CSS-header firmware layout even when GSC headers are used after the parsed DMA offset.

## Test and Build Signals
Compile-time users will fail if the firmware lifecycle API changes. Runtime correctness is visible through state predicate behavior, debug GuC status logs when enabled, and firmware dump output.
