# Research: sources/linux/drivers/gpu/drm/xe/Kconfig.profile

## Purpose
This file defines expert profile-guided scheduler defaults for the Xe driver. The options set job timeout, timeslice, and preemption timeout bounds and whether scheduler timeout limits are applied by default.

## Important APIs/data structures
The integer symbols are `DRM_XE_JOB_TIMEOUT_MAX`, `DRM_XE_JOB_TIMEOUT_MIN`, `DRM_XE_TIMESLICE_MAX`, `DRM_XE_TIMESLICE_MIN`, `DRM_XE_PREEMPT_TIMEOUT`, `DRM_XE_PREEMPT_TIMEOUT_MAX`, and `DRM_XE_PREEMPT_TIMEOUT_MIN`. `DRM_XE_ENABLE_SCHEDTIMEOUT_LIMIT` is a boolean defaulting to enabled.

## Control flow
These symbols are sourced from the top-level Xe Kconfig under an expert-visible profile-guided optimization menu. Defaults are expressed in milliseconds for job timeouts and microseconds for timeslice/preemption values.

## Dependencies
The file relies on the parent menu's `DRM_XE` dependency and expert visibility. Driver scheduler code consumes the generated config values.

## Integration points
GuC scheduling and DRM scheduler policy use these defaults to limit job execution, context timeslicing, and preemption behavior, especially for non-elevated users when limits are enabled.

## Risks
Too-small limits can cause unnecessary preemptions or resets; too-large limits can delay recovery from hung work. Unit mismatches are easy because milliseconds and microseconds are both present. Changing defaults alters user-visible scheduling behavior.

## Test/build signals
Build signals are Kconfig coverage with custom values and default builds. Runtime signals include scheduler timeout clamping, preemption timeout behavior, timeslice behavior under multiple contexts, and elevated versus non-elevated user policy handling.
