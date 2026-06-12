# Research: sources/linux/drivers/pci/controller/plda/pcie-microchip-host.c

## Purpose
This file implements the Microchip AXI PCIe host controller driver for the PLDA-based Microchip platform. It wires the hardware-specific register layout, clocks, interrupt event decoding, MSI fixups, and inbound/outbound address translation into the generic PCI host-common and PLDA helper layers.

## Important APIs/data structures
- `struct mc_pcie` wraps a reusable `struct plda_pcie_rp` plus Microchip bridge and controller register bases.
- `struct event_map`, `struct cause`, and `event_descs[]` translate raw PCIe, ECC, and local interrupt bits into logical event IRQs and readable diagnostics.
- `mc_event_ops` supplies Microchip-specific `get_events()` logic to the common PLDA interrupt demultiplexer.
- `mc_event` identifies which logical event numbers correspond to INTx and MSI.
- `mc_ecam_ops` exposes a host-common ECAM init hook and generic ECAM config operations.

## Control flow
`mc_host_probe()` allocates the per-controller object, maps either the modern `bridge`/`ctrl` resources or legacy combined `apb` resource, disables and clears interrupts, derives MSI vector count and target address from hardware registers, enables optional fabric clocks, and calls `pci_host_common_probe()`. The host-common probe later invokes `mc_platform_init()`, which programs ECAM window 0, fixes the root-port MSI capability, sets outbound memory windows, configures inbound DMA ranges, installs Microchip event callbacks, and calls `plda_init_interrupts()`. Runtime interrupt flow reads hardware status registers, maps set bits to event IRQs, and acknowledges/masks/unmasks through Microchip-specific register descriptors.

## Dependencies
- Depends on `pcie-plda.h` and `pcie-plda-host.c` for common PLDA root-port state, MSI/INTx/event domains, and ATR programming.
- Uses `pci-host-common.h`, `pci-ecam.h`, and generic PCI config accessors for host bridge enumeration.
- Uses platform resources named `bridge`, `ctrl`, or legacy `apb`, plus optional clocks `fic0` through `fic3`.
- Uses OF PCI DMA range parsing to choose inbound windows for coherent and non-coherent designs.

## Integration points
- Registered as a built-in platform driver matching `microchip,pcie-host-1.0`.
- Supplies `mc_ecam_ops` through OF match data to host-common probing.
- Shares the PLDA interrupt domain model but replaces generic event decoding with Microchip ECC, PCIe event, and local-status decoding.
- Programs inbound ATRs for DMA visibility, including special non-coherent MPFS bounce-window mappings.

## Risks
- The file has a global `static struct mc_pcie *port`, so the implementation is not naturally multi-instance safe.
- Inbound range setup is tightly coupled to MPFS hardware assumptions and only supports up to `MC_MAX_NUM_INBOUND_WINDOWS`.
- Interrupt mask polarity differs by event group; mistakes in `event_descs[]` or event numbering can leave events stuck masked or unacknowledged.
- MSI setup relies on hardware-provided vector count and address plus config-space fixups; mismatches can break endpoint MSI delivery.

## Test/build signals
- Build coverage should include the Microchip platform driver and PLDA host support.
- Device-tree validation needs named resources, interrupt child node, clock names, and optional `dma-noncoherent`/DMA ranges.
- Runtime signals include `ECAM at ...` from host-common, successful PCI enumeration, MSI delivery, and ratelimited event messages for injected ECC/local events.
