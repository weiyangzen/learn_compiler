# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_uc.h

## Purpose

This header defines the unified i915 uC container and lifecycle abstraction. It brings GuC, HuC, and GSC uC state together under `struct intel_uc`, exposes driver lifecycle hooks, and provides inline state predicates and ops wrappers used throughout the GT driver.

## Important APIs/Data Structures

`struct intel_uc_ops` is a function table for sanitize, firmware fetch/cleanup, software init/fini, hardware init/fini, and firmware mapping resume. `struct intel_uc` stores the selected ops table, embedded `intel_gsc_uc`, `intel_guc`, and `intel_huc` objects, a retained GuC load error log object, and reset/firmware-table flags.

Public prototypes cover early/late init, driver removal, MMIO init, reset prepare/reset/finish, request cancellation, suspend/runtime suspend, and resume/runtime resume. Macro-generated helpers expose `intel_uc_supports_*`, `intel_uc_wants_*`, and `intel_uc_uses_*` for GuC, HuC, GuC submission, SLPC, RC, and GSC uC. Ops wrapper macros provide no-op defaults when a function pointer is absent.

## Control Flow

Driver code initializes `struct intel_uc`, then calls the wrapper functions. The active ops table decides whether calls perform real GuC/uC work or no-op/off behavior. State checkers are used early and often to gate firmware fetch, hardware init, submission setup, debugfs registration, and reset/suspend logic.

## Dependencies

The header includes the component headers for GSC uC, GuC, GuC RC, GuC submission, GuC SLPC, HuC, and i915 parameters. It relies on component-specific predicates such as `intel_guc_is_supported` and `intel_huc_is_used`.

## Integration Points

This is the central include for code that needs to interact with the i915 microcontroller stack. `intel_uc.c` implements the declared lifecycle. Debugfs, GT probe, reset, runtime PM, and firmware code use its state predicates to avoid duplicating component-specific logic.

## Risks

The generated predicates encode a four-stage state model: supported, wanted, and used are not interchangeable. Misusing `wants` where `uses` is required can enter paths before firmware is fetched; misusing `uses` where `wants` is required can skip required initialization. The ops wrappers silently return defaults when ops are absent, so callers must rely on correct `uc->ops` selection.

## Test/Build Signals

Build coverage should catch missing component predicate declarations. Runtime signals are correct enablement behavior across `enable_guc` modes, no-op behavior when GuC is disabled, and correct gating of submission, HuC, SLPC, RC, GSC, reset, and suspend paths.
