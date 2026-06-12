# Research: sources/linux/lib/pm-notifier-error-inject.c

## Purpose
`pm-notifier-error-inject.c` adapts the generic notifier error-injection helper to power-management notifier events.

## Important APIs/Data Structures
- Module parameter `priority` controls PM notifier ordering.
- `pm_notifier_err_inject` lists hibernation, suspend, and restore prepare events.
- `dir` stores the debugfs subtree for this adapter.

## Control Flow
Module init creates the `pm` debugfs action tree under the shared notifier injector directory and registers the notifier block with `register_pm_notifier()`. On failure it removes the debugfs subtree. Module exit unregisters the notifier and removes debugfs files.

## Dependencies
The file depends on PM suspend notifier constants from `linux/suspend.h`, module infrastructure, and the shared `notifier-error-inject.h` helper.

## Integration Points
Power-management test flows can configure errors in debugfs to force prepare-stage PM notifier failures and exercise rollback/error handling.

## Risks
The shared top-level error-injection directory must exist. Injecting errors into PM prepare events can intentionally abort suspend/hibernate flows, so tests must restore debugfs values afterward. Priority affects whether other PM notifiers run before the injected stop.

## Test/Build Signals
Runtime signals include `pm/actions/*/error` debugfs files and expected suspend/hibernate prepare failures when negative errors are configured. Build requires PM notifier and shared injector support.

