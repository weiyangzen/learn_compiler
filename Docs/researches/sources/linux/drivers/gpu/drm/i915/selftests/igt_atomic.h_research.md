# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_atomic.h

## Purpose
Declares the atomic-section phase interface used by i915 selftests.

## Important APIs/Data Structures
- `struct igt_atomic_section`: name plus begin/end callbacks.
- `igt_atomic_phases[]`: external sentinel-terminated array implemented in `igt_atomic.c`.

## Control Flow
The header only defines types and declarations. Runtime flow is provided by consumers that iterate the phase array and bracket tested code with the callbacks.

## Dependencies
No direct kernel includes beyond normal C declarations; implementation depends on kernel atomic-context APIs.

## Integration Points
Included by test files that need a common way to run the same operation under preempt, softirq, and hardirq constraints.

## Risks
The interface assumes callbacks are correctly paired. Extending the struct or changing sentinel behavior requires coordinated updates to all consumers.

## Test/Build Signals
Compile errors surface if consumers expect different field names or if the implementation symbol is missing.
