# Research: sources/linux/drivers/pci/tph.c

## Purpose
This file implements PCIe TLP Processing Hints (TPH) requester support. It discovers TPH extended capabilities, enables/disables TPH modes, reads ACPI-provided steering tags, writes steering-tag table entries, and saves/restores TPH state across reset or power transitions.

## Important APIs and Data Structures
- `pci_tph_disabled` globally records the `notph`-style disable state.
- Under ACPI, `union st_info` decodes firmware `_DSM` steering-tag information for volatile and persistent memory.
- `pcie_tph_get_st_table_loc()` and `pcie_tph_get_st_table_size()` query TPH table location/size.
- `pcie_tph_get_cpu_st()` asks ACPI for a CPU-associated steering tag.
- `pcie_tph_set_st_entry()` writes an ST entry in MSI-X or TPH capability space.
- `pcie_enable_tph()` and `pcie_disable_tph()` control device TPH requester state.
- `pci_save_tph_state()`, `pci_restore_tph_state()`, `pci_no_tph()`, and `pci_tph_init()` integrate with PCI state management.

## Control Flow
Initialization finds the TPH extended capability and allocates a save buffer sized for the control register plus in-capability ST table entries. Enabling validates that global TPH is not disabled, the device supports the requested ST mode, and the endpoint/root-port requester/completer combination can issue TPH or extended TPH requests. It then programs the mode and request-enable fields.

Setting an ST entry requires TPH enabled and a non-`No ST` mode. The code disables TPH request generation before updating the ST table, writes either MSI-X TPH tag storage or capability-space entries, disables TPH permanently on write error, and restores request enable on success. Save/restore only operates when TPH is present and enabled.

## Dependencies
The file depends on PCIe extended capability accessors, MSI-X TPH tag helpers, ACPI `_DSM` and CPU UID helpers when `CONFIG_ACPI` is enabled, root-port lookup, bitfield macros, and PCI save-buffer infrastructure.

## Integration Points
Device drivers can call exported TPH APIs to enable TPH and populate tags. PCI core init/save/restore paths call the internal state helpers. ACPI firmware supplies CPU locality steering tags, and MSI-X code supplies table updates when the ST table is MSI-X based.

## Risks
ACPI `_DSM` output is treated as a buffer containing a `u64`; malformed firmware data length is not deeply validated in this file. ST table writes must avoid out-of-bounds indexes and unstable live updates, hence the temporary disable. Request type negotiation depends on both requester and root-port completer capabilities. Save buffers omit MSI-X-hosted ST tables because table size returns zero outside capability space.

## Test/Build Signals
Build branches depend on `CONFIG_ACPI`. Runtime signals include TPH capability detection, successful `pcie_enable_tph()` for supported modes, valid steering tags from ACPI, successful MSI-X or capability ST writes, preserved control/ST entries across reset, and `PCIe TPH is disabled` logs after global disable.
