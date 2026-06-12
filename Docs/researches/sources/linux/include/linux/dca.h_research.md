# Research: sources/linux/include/linux/dca.h

## Purpose
`dca.h` declares the Direct Cache Access provider/requester interface. It lets PCI-related providers register DCA capability and lets requester devices obtain CPU-specific tags.

## Important APIs/data structures
`struct dca_provider` stores provider list linkage, operation callbacks, backing device, and provider id. `struct dca_domain` groups providers under a PCI root complex. `struct dca_ops` defines provider callbacks for adding/removing requesters, getting a tag, and checking whether a device is provider-managed.

Provider APIs include `alloc_dca_provider()`, `free_dca_provider()`, `register_dca_provider()`, `unregister_dca_provider()`, and `dca_priv()`. Requester APIs include `dca_add_requester()`, `dca_remove_requester()`, `dca_get_tag()`, and `dca3_get_tag()`. Sysfs helpers and notifier registration functions are also declared.

## Control flow
A provider allocates and registers a `dca_provider`, then requesters add themselves and ask for tags for specific CPUs. Provider add/remove events are broadcast through notifier blocks. Sysfs helpers expose providers and requester slots.

## Dependencies
The header depends on PCI and generic device/list/notifier infrastructure through `linux/pci.h`.

## Integration points
It integrates CPU cache-locality hints with PCI devices and their root-complex domains. Device drivers that can use DCA become requesters; chipset or platform code implementing DCA registers providers.

## Risks
Provider-private storage is placed immediately after `struct dca_provider`, so `priv_size` and `dca_priv()` usage must match. CPU tag semantics are provider-specific. Requester registration must be paired with removal to keep sysfs and provider lists coherent.

## Test/build signals
Build signal is DCA provider and requester drivers compiling against `struct dca_ops`. Runtime signals include provider add/remove notifications, requester sysfs entries, successful tag lookup on valid CPUs, and clean unregister paths.
