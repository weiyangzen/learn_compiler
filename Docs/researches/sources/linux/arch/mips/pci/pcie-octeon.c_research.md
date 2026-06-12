# Research: sources/linux/arch/mips/pci/pcie-octeon.c

## Purpose
This file implements Octeon PCIe root-complex support. It defines Octeon’s PCIe address encodings, supplies direct config-space and memory/I/O access helpers, initializes PCIe RC config state and link training, and contains extensive platform tuning around payload sizes, AER, link setup, and errata workarounds.

## Important APIs/data structures
- `union cvmx_pcie_address`: bitfield view for config, I/O, and memory transactions on Octeon PCIe ports.
- `cvmx_pcie_get_io_base_address()`, `cvmx_pcie_get_mem_base_address()`, and size helpers: derive CPU-visible apertures per port.
- `cvmx_pcie_cfgx_read()` / `cvmx_pcie_cfgx_write()`: indirect access to RC/EP CSRs.
- `__cvmx_pcie_build_config_addr()` and typed config read/write helpers: build direct config transactions for bus/dev/fn/reg.
- `__cvmx_pcie_rc_initialize_config_space()` and `__cvmx_pcie_rc_initialize_link_gen1()`: major RC setup phases.
- Module parameter `pcie_disable` and internal errata-workaround flags.

## Control flow
The file begins by defining the address model for Octeon PCIe transactions and lightweight helpers for I/O and MEM aperture derivation. Config-space CSR accessors choose either NPEI or PEM register blocks depending on SoC features. Direct config accesses call `__cvmx_pcie_build_config_addr()`, which validates bus/device reachability against RC config registers and current link state before returning an address; typed read/write helpers then perform endian-aware loads/stores. RC initialization configures max payload/read request sizes, AER/ECRC/reporting bits, RC command register state, link power management, root-bus numbering, BAR disabling, and interrupt enables. Link bring-up code then selects lane width based on QLM configuration, applies model-specific errata workarounds, and advances the port from reset into a trained host-mode link.

## Dependencies
- Extensive Octeon CSR/register headers for NPEI, PEM, PESC, PCIERC, DPI, SLI, and SRIO blocks.
- Octeon feature/model helpers and errata helpers.
- Linux module parameter support and PCI core types.

## Integration points
- Serves as the low-level hardware engine behind Octeon PCIe host-bridge registration code elsewhere in the MIPS tree.
- Shares Octeon-specific conventions with `pci-octeon.h` and broader platform firmware/board setup.
- The module parameter allows external control over PCIe probing behavior.

## Risks
- The file is highly hardware-specific and errata-driven; wrong feature detection or skipped workarounds can break link training or DMA.
- Many initialization values are derived from SoC family assumptions (CN5xxx vs CN6xxx), so porting mistakes have large blast radius.
- The direct config-address builder returns zero when bus reachability or link state checks fail, silently converting accesses into all-ones read semantics.
- This code configures error reporting aggressively; faulty downstream devices may generate noisy AER/PME behavior.

## Test/build signals
- Successful RC initialization should show trained links and usable config-space access through the derived direct addresses.
- The `pcie_disable` module parameter and any associated runtime logs are important for bring-up isolation.
- Validation should include both payload/request sizing behavior and downstream enumeration on each active PCIe port.
