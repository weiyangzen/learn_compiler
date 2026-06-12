# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_huc.h

## Purpose

This header defines the HuC state object and public HuC management API. It provides the state and helper predicates used by the i915 uC lifecycle, firmware upload/authentication code, debugfs, and delayed GSC loading paths.

## Important APIs/Data Structures

`enum intel_huc_delayed_load_status` models delayed load progress: waiting on GSC, waiting on PXP, or error. `enum intel_huc_authentication_type` identifies GuC auth, GSC auth, and the maximum mode count.

`struct intel_huc` embeds `struct intel_uc_fw fw`, per-authentication status register/mask/value descriptors, delayed-load fence/timer/notifier state, an optional `heci_pkt` VMA for GSCCS auth, and the `loaded_via_gsc` mode flag.

The public API covers sanitize, early/late init and fini, normal init/fini, authentication, status polling, status queries, GSC notifier registration, auth status refresh, and status printing. Inline helpers expose supported/wanted/used, loaded-by-GSC, and wait-required predicates.

## Control Flow

Callers initialize HuC early with firmware type and status register metadata, then perform normal init after firmware selection. During hardware init, callers upload and authenticate HuC according to `loaded_via_gsc` and firmware metadata. Reset/sanitize paths clear transient firmware state and complete delayed-load fences. Debug/status paths use the inline state predicates and `intel_huc_load_status`.

## Dependencies

The header depends on i915 register definitions, i915 software fences, generic uC firmware handling, HuC firmware declarations, Linux notifier and hrtimer types, and forward declarations for bus and VMA types.

## Integration Points

`intel_uc.h` embeds `struct intel_huc` inside `struct intel_uc`. `intel_huc.c` implements the declarations. `intel_huc_fw.c` uses the structure for upload and GSCCS/GSC auth. Debugfs and print helpers rely on the public status and load-status APIs.

## Risks

The inline `intel_huc_wait_required` performs an authentication register read through `intel_huc_is_authenticated`; callers should treat it as more than a pure cached-state check. The `used` predicate asserts the firmware is no longer in the selected transient state, so call ordering around firmware fetch/init matters.

## Test/Build Signals

Compile coverage should catch missing declarations and type visibility. Runtime signals are HuC firmware status transitions, delayed-load fence behavior, debugfs `huc_info`, and successful status checks across GuC-authenticated, GSC-authenticated, and unsupported platforms.
