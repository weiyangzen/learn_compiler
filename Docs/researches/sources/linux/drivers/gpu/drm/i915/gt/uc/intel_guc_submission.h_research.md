# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_submission.h

## Purpose

This header declares the public interface for the i915 GuC submission backend. It allows the broader uC, GT, engine, reset, PM, and diagnostic code to initialize, enable, disable, query, and inspect GuC-based command submission without exposing the large implementation details in `intel_guc_submission.c`.

## Important APIs/Data Structures

The header forward-declares `struct drm_printer` and `struct intel_engine_cs`, includes `intel_guc.h`, and exposes lifecycle functions such as `intel_guc_submission_init_early`, `intel_guc_submission_init`, `intel_guc_submission_enable`, `intel_guc_submission_disable`, and `intel_guc_submission_fini`.

Engine and debug-facing APIs include `intel_guc_submission_setup`, `intel_guc_submission_print_info`, `intel_guc_submission_print_context_info`, and `intel_guc_dump_active_requests`. Power/accounting helpers include `intel_guc_busyness_park`, `intel_guc_busyness_unpark`, and `intel_guc_wait_for_pending_msg`. It also declares `intel_guc_submission_flush_work` and `intel_guc_virtual_engine_has_heartbeat`.

The inline state queries are `intel_guc_submission_is_supported`, `intel_guc_submission_is_wanted`, and `intel_guc_submission_is_used`, backed by booleans stored in `struct intel_guc` plus `intel_guc_is_used`.

## Control Flow

Consumers call early init before firmware load decisions are finalized, then normal init to allocate shared submission state, setup per-engine hooks, enable the backend after GuC communication is live, and disable/fini during unload or reset teardown. Query helpers are used by `intel_uc` state macros and by runtime paths to avoid entering GuC submission code when unsupported or disabled.

## Dependencies

The declarations depend on `intel_guc.h` for `struct intel_guc`, and indirectly on GuC and GT type definitions used by the prototypes. It uses Linux fixed-width types through `<linux/types.h>`.

## Integration Points

`intel_uc.h` includes this header to compose the unified uC state model. `intel_uc.c` invokes the lifecycle hooks. Engine setup code calls `intel_guc_submission_setup`, while debug/error paths call the dump and print helpers. PM code calls the busyness helpers around GT park/unpark.

## Risks

The header is small, but its inline predicates define the semantic difference between supported, wanted, and used. Misusing these helpers can cause callers to enter the backend before firmware is loaded or to skip required cleanup when GuC was selected.

## Test/Build Signals

Build failures here usually indicate mismatched declarations between the header and `intel_guc_submission.c` or missing type visibility. Runtime validation is indirect: GuC submission selection, engine setup, reset, suspend/resume, and debugfs printing should compile and link cleanly against this API.
