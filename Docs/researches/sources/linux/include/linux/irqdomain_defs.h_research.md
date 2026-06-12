# Research: sources/linux/include/linux/irqdomain_defs.h

## Purpose
This header defines IRQ domain bus-token identifiers used to distinguish multiple domains associated with the same firmware node.

## Important APIs and Data Structures
The sole definition is `enum irq_domain_bus_token`, with values for wired interrupts, generic/platform/PCI MSI, nexus, IPI, vendor MSI domains, wakeup, VMD MSI, per-device MSI/MSI-X, DMAR, AMDVI, device MSI, and wired-to-MSI.

## Control Flow
IRQ domain lookup and creation code attaches a token to each domain. Lookup code can then request a domain for a specific interrupt bus class instead of treating all domains under one fwnode as equivalent.

## Dependencies
This file has no external type dependencies beyond C enum support.

## Integration Points
It is consumed by `irqdomain.h`, irqchip drivers, MSI domain code, and firmware interrupt parsing paths.

## Risks
Using `DOMAIN_BUS_ANY` where a specific token is required can match the wrong domain. Adding new tokens must preserve existing users' interpretation of shared firmware nodes.

## Test/Build Signals
Tests should cover systems with multiple domains per controller node, especially wired plus MSI domains, and ensure lookup picks the expected token-specific domain.
