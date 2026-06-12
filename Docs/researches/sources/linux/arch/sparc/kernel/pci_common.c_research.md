# Research: sources/linux/arch/sparc/kernel/pci_common.c

## Purpose
Provides shared SPARC PCI host-bridge support that is reused by controller-specific drivers. The file owns common config-space accessors for `sun4u` and `sun4v`, parses Open Firmware PCI range metadata into Linux resources, and offers generic PCI-status error scanners used by controller interrupt handlers.

## Important APIs/data structures
- `struct pci_ops sun4u_pci_ops` and `struct pci_ops sun4v_pci_ops`: exported config-space backends selected by PBM drivers.
- `config_out_of_range()`: validates bus numbers against `pci_first_busno` and `pci_last_busno`.
- `sun4u_config_mkaddr()`: synthesizes MMIO config-space addresses using `pbm->config_space` and `config_space_reg_bits`.
- `sun4u_read_pci_cfg_host()` / `sun4u_write_pci_cfg_host()`: special-case host-bridge config accesses, including Sabre natural-width quirks.
- `pci_get_pbm_props()`: reads `bus-range` and `ino-bitmap` from the PBM device node into `struct pci_pbm_info`.
- `pci_determine_mem_io_space()`: translates OF `ranges` into `io_space`, `mem_space`, `mem64_space`, offsets, and root resource registrations.
- `pci_scan_for_target_abort()`, `pci_scan_for_master_abort()`, `pci_scan_for_parity_error()`: recursive bus walkers that clear and log device status bits.

## Control flow
- Config reads/writes first validate bus range, then either:
  - use direct MMIO config accesses on `sun4u`, with host bridge slot zero routed through host-specific helpers, or
  - delegate to hypervisor calls on `sun4v` via `pci_sun4v_config_get()` / `pci_sun4v_config_put()`.
- `pci_determine_mem_io_space()` is part of PBM bring-up. It requires the OF `ranges` property, decodes config/IO/MEM windows, fixes overlapping MEM64 windows, registers them under global `ioport_resource`/`iomem_resource`, and optionally reserves the virtual-DMA aperture as an `IOMMU` busy subresource.
- Error scanners are invoked from controller interrupt handlers after controller AFSR/CSR state indicates a PCI fault. They recurse through child buses, clear device status bits, and emit per-device diagnostics.

## Dependencies
- Linux PCI core: `struct pci_bus`, `struct pci_dev`, `pci_read_config_word()`, `request_resource()`.
- OF/platform APIs: `of_get_property()`, PBM `platform_device` nodes, `linux_prom_pci_ranges`.
- SPARC-specific low-level helpers: `pci_config_read{8,16,32}()`, `pci_config_write{8,16,32}()`, `prom_printf()`, `prom_halt()`.
- `pci_sun4v.h` hypervisor wrappers for virtualized config space.

## Integration points
- Controller drivers (`pci_psycho.c`, `pci_sabre.c`, `pci_schizo.c`, `pci_fire.c`, `pci_sun4v.c`) populate `struct pci_pbm_info`, call `pci_determine_mem_io_space()` / `pci_get_pbm_props()`, and install one of the exported `pci_ops`.
- Error handlers in Sabre/Psycho/Schizo invoke the status-scanning helpers after decoding controller-level errors.
- Resource setup here feeds later bus scanning via `pci_scan_one_pbm()`.

## Risks
- Missing or malformed OF `ranges`/`bus-range` properties hard-stop the machine with `prom_halt()`.
- `sun4v_write_pci_cfg()` intentionally ignores hypervisor error returns, so upper layers cannot distinguish silent failure from success.
- Misaligned accesses log and return success instead of a hard failure, which can hide caller bugs.
- MEM64 overlap correction is minimal and assumes the 32-bit MEM window should dominate.

## Test/build signals
- No local tests exist in this file; confidence comes from compile-time linkage against `pci_impl.h`, `pci_sun4v.h`, and PCI core APIs.
- Boot-time printk output for IO/MEM/MEM64 windows is the main operational signal that OF resource parsing succeeded.
- Error-scanner effectiveness depends on controller drivers routing interrupts into these helpers during real hardware fault paths.
