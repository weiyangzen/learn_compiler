# Research: sources/linux/drivers/hwtracing/intel_th/pci.c

## Purpose
`pci.c` is the Intel Trace Hub PCI transport driver. It binds supported Intel NPK/Trace Hub PCI IDs, maps controller BARs, gathers IRQ vectors, supplies hardware capability quirks, and creates the generic Intel TH controller through `intel_th_alloc()`.

## Important APIs/data structures
- `intel_th_pci_probe()` enables the PCI function, requests regions, maps BARs, allocates IRQ vectors, and calls `intel_th_alloc()`.
- `intel_th_pci_remove()` frees the Intel TH controller and PCI IRQ vectors.
- `intel_th_pci_activate()` / `deactivate()` program the NPKDSC TSACT bit for devices requiring TSCU enable.
- Static `intel_th_drvdata` instances describe multiblock-broken and 2.x capabilities.
- `intel_th_pci_id_table[]` maps PCI device IDs to capability data.

## Control flow
Probe requires config and STH software BAR mappings, optionally includes the RTIT BAR if present, appends allocated IRQ resources, then hands the resource array to the core. After a successful core allocation, it installs parent activation callbacks and enables PCI bus mastering. Removal reverses core allocation and IRQ-vector allocation.

## Dependencies
It depends on PCI managed enable/region/iomap helpers, IRQ vector allocation, local `intel_th.h`, and `pci_ids.h`.

## Integration points
This file is the hardware parent for `core.c`: `intel_th_alloc()` stores the controller as PCI driver data and enumerates GTH/STH/output children. The activation callbacks are invoked by output activation in the core.

## Risks
Resource array ordering must match `enum th_mmio_idx`; wrong BAR placement breaks child resource derivation. Capability data controls TSCU, MINTCTL, and multiblock behavior. The deactivate helper currently sets `NPKDSC_TSACT` like activation, so intended disable semantics should be verified against hardware documentation or surrounding history.

## Test/build signals
Build requires PCI support and Intel TH core. Runtime signals include matching a listed PCI ID, successful BAR mappings, allocated IRQ vectors, child `intel_th` devices, and working output activation on devices with and without capability data.
