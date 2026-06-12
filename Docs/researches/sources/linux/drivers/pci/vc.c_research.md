# Research: sources/linux/drivers/pci/vc.c

## Purpose
This file saves and restores PCIe Virtual Channel capability state for VC, VC9, and MFVC extended capabilities. It handles arbitration tables, per-VC control registers, and re-enablement/renegotiation after reset.

## Important APIs and Data Structures
- `pci_vc_save_restore_dwords()` copies dword tables between config space and a save buffer.
- `pci_vc_load_arb_table()` and `pci_vc_load_port_arb_table()` request hardware to load arbitration tables and wait for status bits to clear.
- `pci_vc_enable()` enables matching virtual channels on both ends of a PCIe link when possible.
- `pci_vc_do_save_buffer()` sizes, saves, or restores all VC state in a deterministic order.
- `vc_caps[]` lists MFVC, VC, and VC9 capability IDs and names.
- Public PCI core helpers are `pci_save_vc_state()`, `pci_restore_vc_state()`, and `pci_allocate_vc_save_buffers()`.

## Control Flow
Save-buffer sizing reads VC capability fields, calculates sizes for the port VC arbitration table and each per-resource port arbitration table, and accounts for port/resource control registers. Save copies the port control register first, optional arbitration tables next, then each per-VC table and control register. Restore writes the same order, reloads arbitration tables as needed, preserves existing enable bits for FLR cases, and calls `pci_vc_enable()` when a VC needs re-enabling.

## Dependencies
The file depends on PCIe extended capability config access, bitfield macros, `pci_wait_for_pending()`, PCI save-buffer infrastructure, and PCIe topology helpers such as downstream-port checks and root-bus detection.

## Integration Points
PCI power-management/reset paths allocate save buffers and call save/restore so VC configuration survives device reset. It integrates with config-space capability discovery through `pci_find_ext_capability()` and saved-state lookup through `pci_find_saved_ext_cap()`.

## Risks
VC table layout is variable and derived from config-space fields; bad sizing can corrupt save buffers or miss state. Restore ordering matters because arbitration select may be constrained when multiple low-priority VCs operate. Enabling both link ends relies on matching VC IDs on the upstream device; missing or ambiguous upstream capabilities fall back to enabling only the downstream side. Negotiation or table-load status may remain pending and only logs errors.

## Test/Build Signals
Build signal is PCIe capability support. Runtime signals include allocated save buffers for devices exposing VC/VC9/MFVC, no buffer-size mismatch logs, successful save/restore across FLR or suspend/resume, and absence of `arbitration table failed to load` or `negotiation stuck pending` errors.
