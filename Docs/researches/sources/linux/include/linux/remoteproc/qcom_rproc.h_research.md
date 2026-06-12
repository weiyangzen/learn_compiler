# Research: sources/linux/include/linux/remoteproc/qcom_rproc.h

## Purpose
This header provides Qualcomm remoteproc subsystem-restart notifier interfaces. It standardizes power-up and shutdown event types and lets clients register for notifications tied to a named Qualcomm remote processor.

## Important APIs/data structures
`enum qcom_ssr_notify_type` defines before/after powerup and before/after shutdown events. `struct qcom_ssr_notify_data` carries the subsystem name and whether shutdown was crash-related. APIs are `qcom_register_ssr_notifier` and `qcom_unregister_ssr_notifier`, with stubs when `CONFIG_QCOM_RPROC_COMMON` is disabled.

## Control flow
Clients register a `notifier_block` for a named subsystem. Qualcomm remoteproc common code invokes notifications around prepare/start and stop/unprepare phases. Clients unregister when no longer interested. Disabled builds return `NULL` and success-like unregister behavior.

## Dependencies
It forward-declares `struct notifier_block` and depends on Linux notifier conventions. It uses `IS_ENABLED(CONFIG_QCOM_RPROC_COMMON)` for compile-time selection.

## Integration points
It integrates Qualcomm remoteproc lifecycle events with dependent drivers that must quiesce, restart, or reinitialize around subsystem restarts. The event names align with the generic remoteproc lifecycle but are Qualcomm SSR-specific.

## Risks
Notifier clients must tolerate missing notifier support and must not assume events imply successful firmware operation. Crash state is advisory data from the notification context, and unregister ordering matters during module removal.

## Test/build signals
Build with and without `CONFIG_QCOM_RPROC_COMMON`. Runtime signals include notifier callbacks in the correct order during subsystem boot, shutdown, and crash recovery, plus unregister tests that prevent callbacks after teardown.
