# Research: sources/linux/arch/powerpc/platforms/pseries/msi.c

## Purpose
Implements pSeries MSI/MSI-X provisioning over RTAS. It validates per-device firmware limits, computes PE-level quotas, allocates MSI interrupt domains, queries hardware IRQ numbers, and tears MSI state down when allocations are released.

## Important APIs/data structures
- RTAS helpers: `rtas_change_msi()`, `rtas_disable_msi()`, `rtas_query_irq_number()`.
- Quota helpers: `struct pseries_msi_device`, `struct msi_counts`, `msi_quota_for_device()`.
- Allocation path: `rtas_prepare_msi_irqs()`, `pseries_msi_ops_prepare()`, `pseries_irq_domain_alloc()`.
- Domain/chip objects: `pseries_msi_parent_ops`, `pseries_msi_irq_chip`, `pseries_irq_domain_ops`.
- PHB entry points: `pseries_msi_allocate_domains()`, `pseries_msi_free_domains()`.
- Init/fixup: `rtas_msi_pci_irq_fixup()`, `rtas_msi_init()`.

## Control flow
- Init obtains RTAS tokens for query/change MSI operations and installs `ppc_md.pci_irq_fixup`.
- During device setup, the MSI domain prepare callback:
  - checks OF `ibm,req#msi` or `ibm,req#msi-x` properties;
  - computes PE quota based on total available MSIs and sibling demand;
  - rounds MSI-X requests up to power-of-two where firmware requires it;
  - asks firmware to allocate vectors, trying explicit 32-bit/64-bit MSI or MSI-X variants first and falling back to the older interface when needed.
- Domain allocation then queries the starting hardware IRQ number for the MSI index and allocates one parent IRQ per vector.
- Per-device scratch state (`struct pseries_msi_device`) tracks quota and vectors consumed; teardown disables all MSI state at once because RTAS cannot free a single vector independently.
- Message composition/shutdown hooks are overridden so MSI-X tables are not unnecessarily rewritten and shutdown delegates to the parent domain.

## Dependencies
- RTAS services `ibm,change-msi` and `ibm,query-interrupt-source-number`.
- PCI OF and EEH topology for finding the processing element and quota context.
- Generic Linux MSI domain, irqdomain, and parent-chip infrastructure.
- PHB/controller structures in PowerPC PCI support.

## Integration points
- Creates parent MSI IRQ domains per PHB.
- Hooks the generic MSI framework through `msi_parent_ops`, `irq_chip`, and domain ops.
- Uses OF PE properties (`ibm,pe-total-#msi`, `ibm,req#msi`, `ibm,req#msi-x`) to align Linux allocations with firmware resource accounting.

## Risks
- Firmware constraints are quirky: power-of-two vector counts, no per-vector disable, and split 32-bit vs 64-bit interfaces.
- Quota computation is heuristic for older firmware and depends on PE topology discovery; errors can over- or under-allocate vectors.
- The 32-bit MSI Gen2 hack rewrites MSI address fields for compatibility and is highly platform-specific.
- Allocation failures may return a positive reduced vector count instead of errno, so callers must loop correctly.

## Test/build signals
- Successful init requires both RTAS tokens; otherwise MSI support is disabled early.
- Runtime diagnostics around quota, change-msi return values, and queried HW IRQs are the main signals.
- Domain allocation/free paths should be exercised by PCI drivers requesting MSI/MSI-X on pSeries hardware or guests.
