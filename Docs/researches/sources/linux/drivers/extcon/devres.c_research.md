# Research: sources/linux/drivers/extcon/devres.c

## Purpose
This file provides device-managed wrappers around extcon allocation, registration, and notifier registration. It lets provider and consumer drivers tie extcon cleanup to device lifecycle through devres.

## Important APIs and Data Structures
Exported APIs are `devm_extcon_dev_allocate()`, `devm_extcon_dev_free()`, `devm_extcon_dev_register()`, `devm_extcon_dev_unregister()`, `devm_extcon_register_notifier()`, `devm_extcon_unregister_notifier()`, `devm_extcon_register_notifier_all()`, and `devm_extcon_unregister_notifier_all()`. `struct extcon_dev_notifier_devres` records an extcon device, cable ID, and notifier block for managed unregister.

## Control Flow
Managed allocation creates a devres slot, calls `extcon_dev_allocate()`, sets the parent, and adds the resource. Managed registration allocates an unregister resource only after `extcon_dev_register()` succeeds. Managed notifier helpers register the notifier first, then add a devres action that unregisters either one cable notifier or all-cable notifier on detach.

## Dependencies
The file depends on internal `extcon.h`, the extcon core APIs, and generic devres functions. It is linked into `extcon-core.o`.

## Integration Points
Most provider drivers in this directory use these helpers to simplify probe error paths. Extcon consumers can also use the managed notifier helpers to avoid manual cleanup.

## Risks
The explicit unregister helpers use `devm_extcon_dev_match()` as the devres match function even for notifier resources; that match function compares an `extcon_dev **`, while notifier resources are `struct extcon_dev_notifier_devres`. This is a subtle type mismatch risk for manual managed-notifier unregister calls. Normal automatic cleanup uses the correct release callbacks.

## Test and Build Signals
Build signals are exported symbols in the extcon core. Runtime signals are clean probe deferral/error unwinds in provider drivers and absence of stale extcon devices or notifiers after driver unbind.
