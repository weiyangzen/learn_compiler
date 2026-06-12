# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_device.h

## Purpose
This header defines the shared Panfrost device model, per-file state, feature records, compatible-data contract, MMU context shape, exception codes, and core helper prototypes. It is the central header tying together the Panfrost driver implementation.

## Important APIs/Data Structures
Important structures include `struct panfrost_features`, `struct panfrost_compatible`, `struct panfrost_device`, `struct panfrost_mmu`, `struct panfrost_engine_usage`, and `struct panfrost_file_priv`. It defines PM feature bits, GPU quirk bits, component suspend bits, `ALL_JS_INT_MASK`, and the Panfrost exception enum. Inline helpers include `to_panfrost_device()`, model comparison helpers, `panfrost_high_prio_allowed()`, `panfrost_exception_is_fault()`, and `panfrost_device_schedule_reset()`.

## Control Flow
The header does not execute logic itself, but it establishes state flow. Platform probe allocates `struct panfrost_device`; open creates `struct panfrost_file_priv` with an MMU context and job contexts; GEM mappings reference `struct panfrost_mmu`; job scheduling updates `struct panfrost_engine_usage`; reset scheduling uses the embedded reset workqueue state.

## Dependencies
It depends on atomic, io-pgtable, PM, regulator, spinlock, DRM device/auth/mm, DRM scheduler, and Panfrost devfreq/job headers. Those dependencies reflect shared fields embedded directly in the core structures.

## Integration Points
Nearly every Panfrost source file includes this header. It provides the structure fields used by device lifecycle, DRM ioctls, GEM allocation, MMU mapping, GPU probing, job scheduling, debugfs, fdinfo, devfreq, and fault handling.

## Risks
Because this header exposes many mutable fields directly, changes can have wide blast radius. The exception enum must remain consistent with hardware/uAPI expectations and with `panfrost_exception_infos` in the C file. The `panfrost_model_cmp()` masking behavior affects feature and issue matching. Reset and suspend bitmaps are shared by IRQ handlers and PM paths, so bit definitions must stay aligned with component users.

## Test/Build Signals
Signals include full Panfrost build coverage after any structure change, sparse/compile checks for include-order regressions, runtime probe across multiple compatible-data variants, and fault-path tests confirming exception classification and reset scheduling remain correct.
