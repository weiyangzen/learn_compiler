# Research: sources/linux/arch/mips/pci/pci-lantiq.c

## Purpose
This file implements the Lantiq XWAY PCI host bridge driver. It probes the bridge from device tree, maps its register/config windows, enables clocks and reset GPIOs, programs arbitration and BAR mappings, loads bus ranges from DT, and registers a `pci_controller`.

## Important APIs/data structures
- `ltq_pci_startup()`: low-level hardware initialization routine for clocks, arbitration, BARs, endianness, and reset sequencing.
- `ltq_pci_probe()`: platform-driver probe that maps resources, starts hardware, loads OF ranges, and registers the controller.
- `ltq_calc_bar11mask()`: derives BAR11 size from total RAM.
- Global `__iomem` pointers `ltq_pci_mapped_cfg` and `ltq_pci_membase`.
- `static struct pci_ops pci_ops` and `static struct pci_controller pci_controller`.

## Control flow
`pcibios_init()` registers the `pci-xway` platform driver at `arch_initcall` time. On a compatible DT node, `ltq_pci_probe()` disables `PCI_PROBE_ONLY`, maps the configuration and bridge-register resources, invokes `ltq_pci_startup()`, populates I/O and memory ranges from DT via `pci_load_of_ranges()`, and registers the controller. `ltq_pci_startup()` acquires/enables clocks, optionally selects an external clock, requests a reset GPIO, enables auto-switching to PCI mode, enables command bits in config space, programs arbiter request masks from DT, sets address maps/BAR masks/endian options/burst length, enables the external IRQ wiring, and toggles reset.

## Dependencies
- Lantiq SoC clock, GPIO, EBU, and IRQ helpers from `lantiq_soc.h` and `lantiq_irq.h`.
- DT properties such as `lantiq,bus-clock`, `lantiq,external-clock`, and `req-mask`.
- Config-space callbacks declared in `pci-lantiq.h`.
- Generic MIPS PCI helpers `pci_load_of_ranges()` and `register_pci_controller()`.

## Integration points
- Uses device tree as the authoritative description of clocking, ranges, and reset wiring.
- Shares the mapped config-space base with external read/write ops through `ltq_pci_mapped_cfg`.
- Registers a standard `pci_controller`, so downstream enumeration happens through the common MIPS PCI core.

## Risks
- `ltq_pci_probe()` does not check the return value of `ltq_pci_startup()`, so some startup failures would not block controller registration.
- Clock handling mixes deprecated-style `clk_get()/clk_enable()` calls and explicit `clk_put()` on only one error path.
- Hard-coded BAR/address-map values assume a specific bridge layout and available RAM geometry.
- Reset GPIO handling is optional; boards lacking the line depend entirely on prior hardware state.

## Test/build signals
- Build requires the matching Lantiq PCI ops and DT-backed platform-driver infrastructure.
- Runtime failures surface as `dev_err()` messages for missing clocks/GPIOs or a registration warning from `pcibios_init()`.
- Successful probe should create a PCI root bus from the OF-provided ranges and enable EBU-based interrupt routing.
