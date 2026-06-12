# Research: sources/linux/drivers/accel/habanalabs/common/pci/pci.c

## Purpose
This file implements the common PCI transport layer for HabanaLabs devices. It maps BARs, programs ELBI and iATU windows, selects PCI memory regions, and performs generic PCI bring-up and teardown.

## Important APIs and Data Structures
- `hl_pci_init`, `hl_pci_fini`: top-level PCI lifecycle entry points.
- `hl_pci_bars_map`: requests PCI regions and maps the three 64-bit BAR pairs used by the device.
- `hl_pci_elbi_read`, `hl_pci_elbi_write`: indirect register-access helpers through ELBI config-space registers.
- `hl_pci_iatu_write`, `hl_pci_set_inbound_region`, `hl_pci_set_outbound_region`: iATU programming helpers.
- `hl_get_pci_memory_region`: resolves which configured `hdev->pci_mem_region[]` contains a device address.
- Important data live in `struct hl_device`: `pdev`, `pcie_bar[]`, `pcie_bar_phys[]`, `pci_mem_region[]`, `pldm`, and `asic_prop`.

## Control Flow
- `hl_pci_init` enables PCI memory decoding, marks the device bus master, calls an ASIC-specific BAR mapper, initializes iATU through an ASIC hook, optionally sleeps if firmware completes iATU setup, then sets the DMA mask and max segment size. Failures unwind by unmapping BARs and disabling the PCI device.
- `hl_pci_bars_map` requests regions via `pci_request_regions`, maps BAR0/BAR2/BAR4 as either WC or normal I/O memory, and unwinds all mappings on partial failure.
- ELBI access clears the previous status register, writes the target address and optional data/control, then polls `mmPCI_CONFIG_ELBI_STS` with a timeout. Success returns data or completion; timeout, explicit error bits, and undefined status combinations all return `-EIO`.
- `hl_pci_iatu_write` repoints the DBI window through ELBI, writes the desired DBI register, and tolerates failure when restoring the auxiliary DBI register because firmware security may block it.
- `hl_pci_set_inbound_region` programs an inbound iATU entry either in BAR-match or address-match mode, writes base/end/target registers, and enables the region with packed control bits.
- `hl_pci_set_outbound_region` programs outbound region 0 using a similar ELBI/iATU write sequence.
- `hl_pci_fini` simply unmaps BARs and disables the PCI function.

## Dependencies
- Includes the shared driver header and `pci_general.h`.
- Uses Linux PCI APIs (`pci_enable_device_mem`, `pci_request_regions`, `pci_ioremap_bar`, `pci_write_config_dword`, `dma_set_mask_and_coherent`, etc.).
- Relies on `hdev->asic_funcs->pci_bars_map` and `hdev->asic_funcs->init_iatu` for ASIC-specific integration.
- Uses tracepoints for ELBI read/write events.

## Integration Points
- This is the generic PCI layer consumed during device probe and released during device removal/reset teardown.
- ELBI and iATU helpers are shared infrastructure that ASIC-specific code can call when programming PCI controller windows.
- `hl_get_pci_memory_region` supports address classification for later memory-access paths in the driver.

## Risks
- ELBI access is timeout-based polling; if firmware or hardware is slow, all higher-level register access through this path fails as `-EIO`.
- `hl_pci_iatu_write` intentionally ignores one ELBI restore failure because security may block it, so diagnosis of DBI-window state issues can be subtle.
- BAR mapping assumes exactly three 64-bit BARs at indexes 0, 2, and 4. Hardware layout changes would require coordinated updates.
- Initialization ordering matters: BARs must exist before iATU setup, and DMA mask programming happens only after the controller is initialized.

## Test/Build Signals
- Build coverage comes from this file being compiled into `common/pci/pci.o` and linked through the PCI Makefile fragment.
- Runtime signals are explicit: errors for region requests, BAR mapping, ELBI timeout/status failures, iATU setup problems, and DMA mask configuration failures.
- Tracepoints `trace_habanalabs_elbi_read` and `trace_habanalabs_elbi_write` provide useful observability when validating indirect PCI register access.
