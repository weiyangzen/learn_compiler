# Research: sources/linux/drivers/dca/dca-core.c

## Purpose

This file implements the Direct Cache Access service core. It manages DCA domains and providers, lets requester devices register for DCA service, resolves provider tags for CPUs, exposes notifier hooks for provider add/remove events, and initializes the DCA subsystem.

## Important APIs/Data Structures

- Global state includes `dca_domains`, `dca_provider_chain`, `dca_lock`, and the `dca_providers_blocked` compatibility flag.
- Provider/requester APIs are `register_dca_provider()`, `unregister_dca_provider()`, `dca_add_requester()`, `dca_remove_requester()`, `dca3_get_tag()`, and `dca_get_tag()`.
- Provider construction helpers are `alloc_dca_provider()` and `free_dca_provider()`.
- Internal helpers such as `dca_pci_rc_from_dev()`, `dca_allocate_domain()`, `dca_get_domain()`, and `dca_find_provider_by_dev()` define the domain-selection logic.

## Control Flow

- `arch_initcall(dca_init)` logs startup and initializes the sysfs layer.
- Providers call `register_dca_provider()`, which creates sysfs state first, then inserts the provider into the domain list, creating a domain if needed, and notifies listeners.
- Requesters call `dca_add_requester()`, which finds a matching provider in the same PCI root-complex domain, asks the provider to allocate a requester slot, and then creates the corresponding sysfs requester node.
- Tag lookups (`dca3_get_tag()` / `dca_get_tag()`) reuse the provider-selection logic and call the provider’s `get_tag` operation under the raw spinlock.
- Provider removal notifies listeners, detaches the provider from its domain, destroys the domain if it becomes empty, and tears down sysfs state.

## Dependencies

- PCI-backed device topology assumptions, notifier chains, sysfs helpers from `dca-sysfs.c`, and the public DCA API in `<linux/dca.h>`.

## Integration Points

- Hardware-specific DCA providers plug in through `struct dca_ops`.
- DCA-capable clients use the exported requester and tag APIs.
- `dca-sysfs.c` provides the visible class devices for providers and requesters.

## Risks

- The domain model is keyed on PCI root complexes, so nonstandard provider placement or stale domain membership would give requesters the wrong provider.
- The compatibility logic that blocks mixed IOAT v3.0-style providers is global and easy to overlook.
- Provider add/remove races affect both runtime service and sysfs visibility, so ordering between notifier calls, list updates, and sysfs cleanup matters.

## Test/Build Signals

- Build signal: the file exports the public DCA API and must link with `dca-sysfs.c`.
- Runtime signal: startup log output, successful provider registration, requester creation, and correct tag retrieval per CPU indicate the service core is working.

