# Research: sources/linux/drivers/pci/controller/plda/pcie-plda.h

## Purpose
This header defines the shared PLDA PCIe host-controller register offsets, event numbering, state structures, exported helper prototypes, and small inline register helpers used by PLDA-based host drivers.

## Important APIs/data structures
- Register macros cover root-port enablement, class code, MSI/MSI-X flags, local interrupt masks/status, inbound/outbound ATR tables, and config-space offsets.
- `enum plda_int_event` defines logical PLDA local event classes; `EVENT_PM_MSI_INT_INTX` and `EVENT_PM_MSI_INT_MSI` map them into the hardware event range.
- `struct plda_msi` stores MSI domain state, vector address, vector count, and allocated-vector bitmap.
- `struct plda_pcie_rp` is the common root-port object passed between generic PLDA code and platform drivers.
- `struct plda_event_ops`, `struct plda_pcie_host_ops`, and `struct plda_event` are the extension points for platform-specific event decoding and init/deinit.

## Control flow
The header has no standalone runtime flow, but its inline helpers perform common root-port configuration writes: enable root-port mode, set PCI bridge class code, mark prefetchable windows as 64-bit capable, disable LTR forwarding, disable nonzero functions, and zero or set the root-complex BAR.

## Dependencies
- Consumed directly by `pcie-plda-host.c`, `pcie-microchip-host.c`, and `pcie-starfive.c`.
- Requires Linux PCI, IRQ domain, MSI, bitfield, and I/O accessor types from including C files.
- Encodes PLDA hardware register layout, so the values must match the IP integration used by platform drivers.

## Integration points
- The function prototypes are the contract between platform drivers and the common PLDA host implementation.
- Event constants align the IRQ domain hwirq numbering used by common and platform-specific event handlers.
- Inline helpers let platform code perform standard PLDA setup while still sequencing board-specific resets, clocks, and syscon writes.

## Risks
- Register definitions are global to all PLDA users; a SoC-specific variant with incompatible offsets can break shared helpers.
- Several mask definitions are zero for reserved events, so event maps must avoid assuming every logical event has a usable mask.
- The header documents INTx as one logical event but four hardware bits, which is easy to mishandle in event-to-register conversion.
- `struct plda_pcie_rp` layout is shared across files, so field initialization order and required fields are implicit.

## Test/build signals
- Header changes require building all PLDA users.
- Runtime coverage should include inline helper effects visible in config space: root-port class code, BAR0/1 behavior, prefetchable memory support, and LTR disablement.
- Interrupt testing should verify event numbers remain aligned with `pcie-plda-host.c` demultiplexing.
