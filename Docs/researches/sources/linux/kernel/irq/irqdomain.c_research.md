# Research: sources/linux/kernel/irq/irqdomain.c

## Purpose
`irqdomain.c` implements the generic IRQ domain layer that maps firmware or hardware interrupt numbers into Linux virtual IRQs. It supports flat, legacy, no-map, and hierarchical domains, plus domain publication, reverse maps, firmware-node naming, debugfs inspection, and activation/deactivation hooks used by interrupt controller drivers.

## Important APIs/Data Structures
- Global state: `irq_domain_list`, `irq_domain_mutex`, and `irq_default_domain` track registered domains and the fallback domain for legacy users.
- `struct irq_domain` is allocated by `__irq_domain_create()` with optional linear reverse map storage and a radix-tree fallback for larger hardware IRQ numbers.
- `struct irqchip_fwid` wraps synthetic IRQ-chip firmware nodes created by `__irq_domain_alloc_fwnode()` and released by `irq_domain_free_fwnode()`.
- Public creation/removal APIs include `irq_domain_instantiate()`, `irq_domain_create_simple()`, `irq_domain_create_legacy()`, `irq_domain_remove()`, and `irq_domain_update_bus_token()`.
- Mapping APIs include `irq_domain_associate()`, `irq_create_mapping_affinity()`, `irq_create_fwspec_mapping()`, `irq_create_of_mapping()`, `irq_dispose_mapping()`, and `__irq_resolve_mapping()`.
- Hierarchy APIs include `__irq_domain_alloc_irqs()`, `irq_domain_free_irqs()`, `irq_domain_alloc_irqs_parent()`, `irq_domain_free_irqs_parent()`, `irq_domain_push_irq()`, `irq_domain_pop_irq()`, `irq_domain_activate_irq()`, and `irq_domain_deactivate_irq()`.

## Control Flow
Domain creation validates sizing and no-map constraints, allocates a domain, names it from a firmware node or synthetic fallback, initializes reverse-map storage, attaches parent/root hierarchy state when enabled, optionally allocates generic chips, runs domain init callbacks, publishes the domain under the global mutex, and pre-associates fixed mappings for legacy domains. Interrupt mapping translates a firmware specifier through `translate` or `xlate`, finds an existing reverse-map entry if present, validates trigger-type compatibility, and either creates a simple mapping or allocates a hierarchy. Disposal reverses that path by disassociating a flat mapping or freeing a hierarchical allocation. Hierarchical allocation allocates descriptors, builds a parent `irq_data` chain, calls domain `alloc`, trims disconnected hierarchy levels, publishes reverse maps, and rolls back descriptor and hierarchy state on failure. Activation recurses from parent to child and rolls back parent activation if a child activation fails.

## Dependencies
The file depends on core IRQ descriptor APIs (`irq_alloc_descs`, `irq_free_descs`, `irq_get_irq_data`, handlers, status flags), firmware abstractions (`fwnode`, OF, ACPI, software nodes), radix trees, RCU, mutexes, debugfs, generic chips, MSI helpers for wired-to-MSI allocation/free, and `struct irq_domain_ops` callbacks supplied by interrupt controller drivers.

## Integration Points
Device-tree and firmware parsing enters through `of_phandle_args_to_fwspec()`, `irq_find_matching_fwspec()`, and `irq_create_fwspec_mapping()`. MSI domains integrate through hierarchy allocation and special handling for `IRQ_DOMAIN_FLAG_MSI_DEVICE`. Interrupt controller drivers call `irq_domain_set_hwirq_and_chip()` and `irq_domain_set_info()` from allocation callbacks to wire IRQ chips and flow handlers. `/sys/kernel/debug/irq/domains` style output is provided when generic IRQ debugfs is configured.

## Risks
The reverse map and hierarchy are protected by the root domain mutex; bypassing that lock can leave stale RCU/radix mappings. Trigger-type mismatches on already-created mappings are rejected because reprogramming a live interrupt could break hardware delivery. `irq_domain_push_irq()` and `irq_domain_pop_irq()` only do a non-race-free action check before changing hierarchy, so callers must use them before `request_irq()` or after `free_irq()`. Firmware-node name ownership is conditional through `IRQ_DOMAIN_NAME_ALLOCATED`; incorrect naming paths can leak or double-free strings. Hierarchy trim markers use `ERR_PTR(-ENOTCONN)` in `irq_data->chip`, so invalid marker placement corrupts allocation semantics.

## Test/Build Signals
Build coverage depends heavily on `CONFIG_IRQ_DOMAIN_HIERARCHY`, `CONFIG_IRQ_DOMAIN_NOMAP`, `CONFIG_SPARSE_IRQ`, and `CONFIG_GENERIC_IRQ_DEBUGFS`. Runtime signals include successful boot-time domain registration, absence of `WARN_ON()` messages for duplicate mappings or oversized hwirqs, valid `/proc/interrupts` hardware IRQ columns, and debugfs domain entries showing expected names, flags, parents, and map counts. MSI and wired interrupt users exercise the hierarchical and firmware-spec mapping paths.
