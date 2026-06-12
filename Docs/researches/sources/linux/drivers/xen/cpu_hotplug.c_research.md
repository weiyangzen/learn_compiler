# Research: sources/linux/drivers/xen/cpu_hotplug.c

## Purpose
This file implements Xen VCPU hotplug integration through xenstore. It watches Xen's `cpu/*/availability` nodes and updates Linux CPU present/online state accordingly.

## Important APIs/data structures
Key helpers are `vcpu_online()`, `vcpu_hotplug()`, `enable_hotplug_cpu()`, `disable_hotplug_cpu()`, `handle_vcpu_hotplug_event()`, and `setup_cpu_watcher()`. A static `xenbus_watch` observes the `cpu` xenstore subtree, and a xenstore notifier registers that watch once xenstore is ready.

## Control flow
Late init checks the domain type, registers a xenstore notifier, and later installs the CPU watch. Setup also scans all possible CPUs and disables those marked offline. Watch callbacks parse the CPU id from the xenstore path, read `availability`, and either register/present the CPU or offline/unregister it under the device hotplug lock.

## Dependencies
It depends on Xen domain detection, xenbus and xenstore notifiers, architecture hooks `xen_arch_register_cpu()` and `xen_arch_unregister_cpu()`, Linux CPU hotplug/device APIs, and CPU masks.

## Integration points
The Xen toolstack controls VCPU availability in xenstore. Linux CPU hotplug state and device model are updated to reflect that state, enabling normal CPU online/offline behavior for Xen guests.

## Risks
Path parsing uses `sscanf()` after a substring search and trusts the parsed CPU id after range checks. Xenstore read failures are noisy for non-initial domains. `disable_hotplug_cpu()` must avoid offlining non-hotpluggable CPUs. Registering a static watch without unregister logic is acceptable for lifetime init code but not reusable.

## Test/build signals
Build with Xen and CPU hotplug support. Runtime tests should toggle xenstore `cpu/N/availability`, cover invalid/missing states, verify possible/present/online transitions, and test PV/PVH vs unsupported domain gating.
