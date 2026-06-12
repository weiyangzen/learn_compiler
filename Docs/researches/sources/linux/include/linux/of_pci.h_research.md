# Research: sources/linux/include/linux/of_pci.h

## Purpose
Declares Device Tree helpers for PCI host bridges, PCI address parsing, DMA ranges, and MSI/domain association.

## Important APIs/data structures
APIs include `of_pci_get_host_bridge_resources`, `of_pci_parse_bus_range`, `of_get_pci_domain_nr`, `of_pci_check_probe_only`, `of_pci_dma_range_parser_init`, and MSI-related lookup helpers depending on configuration.

## Control flow
PCI host bridge code parses bus ranges and window resources from DT, determines domain numbering and probe policy, parses DMA ranges, and associates devices or host bridges with MSI domains.

## Dependencies
Depends on OF address/range parsing, PCI resource structures, IRQ/MSI domain support, and PCI host bridge bindings.

## Integration points
Integrates DT-described PCI host bridges with the PCI core's bus/resource/domain/MSI setup.

## Risks
Incorrect ranges or bus numbers can hide devices or assign overlapping resources. Domain-number and MSI-domain defaults vary by platform, so callers must handle absent properties.

## Test/build signals
Build signals include PCI host bridge code compiling under OF and stubs. Runtime signals include enumerated PCI buses, correct resource windows, domain numbers, and working MSI interrupts.
