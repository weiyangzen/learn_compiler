# Research: sources/linux/lib/memory-notifier-error-inject.c

## Purpose
This file implements a module that injects errors into memory notifier callbacks for testing memory hotplug error paths.

## Important APIs/Data Structures
It defines a module parameter `priority`, a `struct notifier_err_inject` with actions for `MEM_GOING_ONLINE` and `MEM_GOING_OFFLINE`, and a debugfs directory pointer `dir`.

## Control Flow
On module initialization, it creates notifier error-injection debugfs controls with `notifier_err_inject_init`, then registers the notifier with `register_memory_notifier`. If registration fails, it removes the debugfs tree. On exit, it unregisters the notifier and removes debugfs controls.

## Dependencies
It depends on `linux/kernel.h`, `linux/module.h`, `linux/memory.h`, and the local `notifier-error-inject.h`. It also depends on debugfs support exposed by the notifier error-injection helper.

## Integration Points
The module integrates with the memory hotplug notifier chain and the common notifier error-injection framework. Users control injected failures through debugfs under the memory error-injection directory.

## Risks
This module intentionally causes notifier failures, so loading it in production-like environments can disrupt memory online/offline operations. Cleanup must unregister before removing debugfs state to avoid dangling controls. Priority changes can affect ordering relative to other notifiers.

## Test/Build Signals
Successful module load creates debugfs entries and registers the memory notifier. Functional validation is observing controlled failure returns during memory hotplug notifier events.
