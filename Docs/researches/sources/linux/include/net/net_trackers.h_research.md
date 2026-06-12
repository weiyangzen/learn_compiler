# Research: sources/linux/include/net/net_trackers.h

## Purpose
This header defines tracker typedefs used to debug netdevice and net namespace reference lifetimes.

## Important APIs and Data Structures
When `CONFIG_NET_DEV_REFCNT_TRACKER` is enabled, `netdevice_tracker` is a `struct ref_tracker *`; otherwise it is an empty struct. Similarly, `netns_tracker` depends on `CONFIG_NET_NS_REFCNT_TRACKER`.

## Control Flow
Code can include tracker fields and pass tracker addresses to get/put helpers without changing structure layouts too much across debug and non-debug builds.

## Dependencies
It depends on ref tracker configuration symbols and forward declaration of `struct ref_tracker`.

## Integration Points
The typedefs are used by netdevice and netns reference APIs, including `net_namespace.h` and device-owning structures.

## Risks
Consumers must treat trackers as opaque and not assume pointer size in disabled configs. Mismatched allocation/free tracker calls can create false leak reports in debug builds.

## Test and Build Signals
Build signals include reference-tracker enabled and disabled configs. Runtime signals are useful reference leak diagnostics when trackers are enabled and no overhead-sensitive behavior changes when disabled.
