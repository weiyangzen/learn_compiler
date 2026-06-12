# Research: sources/linux/lib/netdev-notifier-error-inject.c

## Purpose
This file implements a module that injects failures into network-device notifier events. It is a test aid for exercising error-handling paths in netdevice event consumers.

## Important APIs/Data Structures
It defines a module parameter `priority`, a `struct notifier_err_inject` containing actions for netdevice events, and a debugfs directory pointer `dir`. The action list includes events such as device registration, changemtU, pre-up, going down, change upper, and bond-related notifications.

## Control Flow
Module initialization creates debugfs controls through `notifier_err_inject_init`, then registers the notifier with `register_netdevice_notifier`. If registration fails, it removes debugfs state. Module exit unregisters the notifier and removes the debugfs tree.

## Dependencies
It depends on kernel module infrastructure, netdevice notifier APIs, and the local common `notifier-error-inject.h`. The debugfs notifier error-injection framework supplies user controls.

## Integration Points
The module hooks into the global netdevice notifier chain. Test users can configure which notifier actions should return injected errors through debugfs.

## Risks
This intentionally disrupts netdevice operations and should be used only in controlled tests. Incorrect priority can change which consumers see events before failure. Cleanup ordering must prevent notifier callbacks from referencing removed debugfs/config state.

## Test/Build Signals
Successful module load creates the netdevice error-injection debugfs directory and registers the notifier. Functional signals are injected failures during selected netdevice events and clean unregister on module removal.
