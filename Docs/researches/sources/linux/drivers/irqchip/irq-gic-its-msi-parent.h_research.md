# Research: sources/linux/drivers/irqchip/irq-gic-its-msi-parent.h

## Purpose
`irq-gic-its-msi-parent.h` declares the exported MSI parent operation tables for GIC ITS implementations. It is a small private bridge between ITS controller code and the MSI parent helper implementation.

## Important APIs/Data Structures
- `gic_v3_its_msi_parent_ops` exposes GICv3 ITS MSI parent behavior.
- `gic_v5_its_msi_parent_ops` exposes GICv5 ITS MSI parent behavior.
- Both are `struct msi_parent_ops` values defined in `irq-gic-its-msi-parent.c`.

## Control Flow
This header has no direct control flow. ITS setup code includes it and supplies one of the declared operation tables when creating an MSI parent domain.

## Dependencies
The header depends on `struct msi_parent_ops` being visible to the including source. It is protected by a standard include guard.

## Integration Points
Used by GICv3 and GICv5 ITS code to share the common MSI parent-domain policy without duplicating prepare and teardown logic.

## Risks
The header does not include the MSI type declaration itself, so include order must provide it. Any rename or signature change in the exported ops affects ITS domain creation.

## Test/Build Signals
Build validation comes from ITS source files resolving both extern symbols. Runtime validation is indirect through successful MSI parent domain creation.
