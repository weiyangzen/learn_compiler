# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_breadcrumbs.h

## Purpose
This header declares the breadcrumb subsystem API and small inline helpers for parking, unparking, signaling, and reference management.

## Important APIs/Data Structures
- Lifecycle declarations: `intel_breadcrumbs_create()`, `intel_breadcrumbs_free()`, `intel_breadcrumbs_reset()`, and `__intel_breadcrumbs_park()`.
- Inline PM/activity helpers: `intel_breadcrumbs_unpark()` and `intel_breadcrumbs_park()`.
- Request hooks: `i915_request_enable_breadcrumb()` and `i915_request_cancel_breadcrumb()`.
- Context cleanup hook: `intel_context_remove_breadcrumbs()`.
- Reference helpers: `intel_breadcrumbs_get()` and `intel_breadcrumbs_put()`.

## Control Flow
The inline park/unpark functions maintain `b->active`; the last park calls into the implementation to drain and disarm IRQ state. `intel_engine_signal_breadcrumbs()` queues the breadcrumb `irq_work` for an engine. Kref helpers delegate destruction to `intel_breadcrumbs_free()`.

## Dependencies
- Includes Linux atomic and irq_work support.
- Includes `intel_breadcrumbs_types.h` for the structure definition.
- Depends on forward-declared request, context, engine, and printer types in consumer contexts.

## Integration Points
- Included by engine setup, request completion, and debug dump code.
- Provides the callable boundary between hardware IRQ handlers and software fence signaling.

## Risks
- `intel_engine_signal_breadcrumbs()` assumes `engine->breadcrumbs` is valid.
- Park/unpark active accounting must stay balanced with engine PM transitions.
- Kref users must not access breadcrumbs after `intel_breadcrumbs_put()` may free them.

## Test/Build Signals
- Compile checks validate inline access to `intel_breadcrumbs` fields.
- Runtime diagnostics use `intel_engine_print_breadcrumbs()`.
- Breadcrumb selftest coverage is indirect through request and engine tests.
