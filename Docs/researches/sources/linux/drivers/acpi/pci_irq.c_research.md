# Research: sources/linux/drivers/acpi/pci_irq.c

## Purpose
`pci_irq.c` resolves ACPI PCI interrupt routing tables (`_PRT`) into Linux IRQ assignments. It interprets link-device or static GSI routes, applies platform quirks, supports bridge-derived routing when a device lacks a direct entry, and manages registration/unregistration of those GSIs.

## Important APIs/Data Structures
The main runtime object is `struct acpi_prt_entry`, which normalizes one `_PRT` route into segment/bus/device/pin plus either a link handle or static GSI index.

Important entry points are:
- `acpi_pci_irq_lookup()`
- `acpi_pci_irq_enable()`
- `acpi_pci_irq_disable()`

Key helpers are `acpi_pci_irq_find_prt_entry()`, `acpi_pci_irq_check_entry()`, `do_prt_fixups()`, `acpi_reroute_boot_interrupt()`, and `acpi_isa_register_gsi()`.

## Control Flow
Route discovery starts with `acpi_pci_irq_lookup()`, which first asks the parent bridge or root bridge for `_PRT` and looks for a direct match. On x86 with IO-APIC support, it may reroute boot interrupts for known bridge variants.

If no direct entry exists, the code walks up the PCI bridge chain, swizzling the interrupt pin at each hop and reusing the parent bridge’s `_PRT` information when possible. CardBus bridges are handled specially by inheriting the bridge pin.

`acpi_pci_irq_enable()` is the main attachment path. It skips devices with no INTx pin or already-managed IRQs, looks up the route, resolves link devices through `acpi_pci_link_allocate_irq()` when needed, falls back to ISA IRQ registration in limited cases, and finally registers the resulting GSI with `acpi_register_gsi()`.

`acpi_pci_irq_disable()` reverses that work unless the device is in a suspend-prepared state where IOAPIC configuration should be preserved. It frees link-device allocations if present and unregisters the GSI.

## Dependencies
The file depends on ACPI routing-table APIs, ACPI PCI link helpers, generic PCI topology and swizzle logic, interrupt registration helpers, DMI for quirk matching, and architecture-specific IRQ model details.

## Integration Points
This is the ACPI-side interrupt-routing backend used during PCI device setup. It converts firmware routing descriptions into the IRQ data that PCI drivers eventually consume.

It also integrates with platform-specific quirks: known broken `_PRT` entries are corrected through DMI, and some x86 bridges trigger rerouting from IO-APIC GSIs to legacy IRQs.

## Risks
Firmware `_PRT` tables are a frequent source of defects, which is why the file contains explicit DMI-based source rewrites. Any unhandled quirk can leave a device unroutable or wrongly routed.

The fallback path that derives routing from ancestor bridges is necessary but subtle, especially with swizzling and CardBus behavior.

Interrupt polarity defaults depend on the ACPI IRQ model, so cross-architecture correctness matters here.

## Test/Build Signals
Runtime logs and `dev_dbg()` traces around route discovery, link-device allocation, and GSI registration are the main validation signals.

Successful PCI device bring-up with working interrupts is the practical end-to-end test. Build-wise, the file’s coverage of `CONFIG_X86_IO_APIC`, ISA/EISA, and architecture IRQ-model branches means configuration diversity is important.
