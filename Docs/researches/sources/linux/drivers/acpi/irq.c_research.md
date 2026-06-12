# Research: sources/linux/drivers/acpi/irq.c

## Purpose
This file is the ACPI GSI/IRQ translation layer. It converts ACPI interrupt descriptions into Linux IRQ mappings, exposes helpers for looking up one interrupt resource from `_CRS`, and maintains the ACPI IRQ model and GSI-domain dispatcher chosen by the architecture.

## Important APIs/Data Structures
- Global state includes `acpi_irq_model`, `acpi_get_gsi_domain_id`, and the optional fallback `acpi_gsi_to_irq_fallback`.
- `acpi_gsi_to_irq()`, `acpi_register_gsi()`, and `acpi_unregister_gsi()` are the core exported mapping helpers.
- `acpi_irq_get()` resolves one ACPI interrupt resource into a Linux `struct resource`.
- `acpi_irq_get_affinity()` exposes interrupt affinity data when the irqchip provides it.
- `struct acpi_irq_parse_one_ctx` plus `acpi_irq_parse_one_cb()` implement indexed parsing across IRQ and extended IRQ resources in `_CRS`.

## Control Flow
- Producers can map a raw GSI directly with `acpi_register_gsi()` or query an existing mapping with `acpi_gsi_to_irq()`.
- For device-centric lookup, `acpi_irq_get()` calls `acpi_irq_parse_one()`, which walks `_CRS`, finds the indexed IRQ resource, fills an `irq_fwspec`, resolves the matching irqdomain, and creates the mapping.
- Extended IRQ resources can reference another interrupt-controller device through `resource_source`; `acpi_get_irq_source_fwhandle()` resolves that to a `fwnode`.
- Architecture code initializes the model and dispatcher with `acpi_set_irq_model()` and may install a fallback translator or create child IRQ hierarchies with `acpi_irq_create_hierarchy()`.

## Dependencies
- ACPI resource walking and IRQ-attribute helpers.
- Linux irqdomain, fwnode, and IRQ mapping infrastructure.
- Architecture-provided dispatcher callbacks and optional fallback translation.

## Integration Points
- ACPI-enumerated drivers use `acpi_irq_get()` to turn `_CRS` interrupts into Linux resources without understanding ACPI resource layouts directly.
- Architecture code sets the GSI routing policy that every other function in this file depends on.
- Hierarchical irqdomain users can layer a new domain on top of the ACPI GSI domain in GIC-based systems.

## Risks
- Most helpers assume `acpi_get_gsi_domain_id()` has been initialized correctly; missing dispatcher setup produces mapping failure.
- `_CRS` parsing is index-based across possibly mixed IRQ resource entries, so callers must supply the correct logical interrupt index.
- `acpi_unregister_gsi()` has an explicit guard for legacy GIC SGIs/PPIs (`gsi < 16`), reflecting architecture-specific semantics that callers must respect.

## Test/Build Signals
- Successful build requires ACPI resource helpers plus irqdomain support.
- Runtime signals include successful interrupt-resource resolution for ACPI devices and correct deferred-probe behavior when the irqdomain is not ready yet.
- `acpi_irq_get_affinity()` returning non-NULL is a higher-level signal that the underlying irqchip populated affinity metadata.
