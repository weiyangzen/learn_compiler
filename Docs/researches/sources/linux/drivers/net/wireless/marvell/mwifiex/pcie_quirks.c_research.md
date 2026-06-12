# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/pcie_quirks.c

## Purpose

`pcie_quirks.c` provides platform-specific PCIe reset handling for mwifiex devices. It detects selected Microsoft Surface systems with DMI matching and enables a quirk that resets the Wi-Fi function by power-cycling the device and its upstream bridge through D3cold instead of relying only on PCI function-level reset.

## Important APIs and Data Structures

- `mwifiex_quirk_table[]` is a `struct dmi_system_id` table matching Surface Pro 4, Surface Pro 5, Surface Pro 5 LTE, Surface Pro 6, Surface Book 1, Surface Book 2, Surface Laptop 1, and Surface Laptop 2.
- Each table entry stores `QUIRK_FW_RST_D3COLD` in `driver_data`.
- `mwifiex_initialize_quirks(struct pcie_service_card *card)` checks the DMI table, copies matching quirk bits into `card->quirks`, and logs the active state.
- `mwifiex_pcie_set_power_d3cold()` saves PCI state, disables the PCI function if enabled, and sets `PCI_D3cold`.
- `mwifiex_pcie_set_power_d0()` restores the function to `PCI_D0`, enables the device, and restores saved PCI config state.
- `mwifiex_pcie_reset_d3cold_quirk(struct pci_dev *pdev)` power-cycles both the Wi-Fi PCI function and its upstream bridge, then brings the bridge and function back to D0.

## Control Flow

During PCIe probe, `pcie.c` calls `mwifiex_initialize_quirks()`. The function uses `dmi_first_match()` against `mwifiex_quirk_table`; if a match exists, `card->quirks` receives the entry's `driver_data`. Later, during PCI reset preparation, `pcie.c` checks `card->quirks & QUIRK_FW_RST_D3COLD` and calls `mwifiex_pcie_reset_d3cold_quirk()`.

The reset quirk logs that D3cold reset is being used, finds the upstream bridge with `pci_upstream_bridge()`, places the Wi-Fi function into D3cold, places the upstream bridge into D3cold, then restores the bridge to D0 before restoring the Wi-Fi function to D0. The order is intentional because some affected systems report or manage the parent bridge power state incorrectly.

## Dependencies

- Linux DMI matching through `<linux/dmi.h>`.
- Linux PCI power-management APIs through declarations included by `pcie_quirks.h` and `pcie.h`.
- `struct pcie_service_card` and `QUIRK_FW_RST_D3COLD` from the PCIe mwifiex headers.
- Probe and reset sequencing in `pcie.c`.

## Integration Points

- `mwifiex_initialize_quirks()` is called by `mwifiex_pcie_probe()` after chip metadata and device-tree validation.
- `mwifiex_pcie_reset_d3cold_quirk()` is called by `mwifiex_pcie_reset_prepare()` before `mwifiex_reinit_sw()` runs in reset completion.
- The `card->quirks` bitmask is stored on `struct pcie_service_card`, making quirk state available across the PCIe driver's lifecycle.

## Risks

- `pci_upstream_bridge(pdev)` is assumed to return a valid parent bridge; the function does not guard against `NULL` before power operations.
- DMI strings are exact matches. Firmware or product naming changes can prevent the quirk from enabling on affected hardware or enable it only for listed SKUs.
- D3cold cycling changes parent bridge state as well as the endpoint. On systems outside the intended matches this could disrupt other devices behind the bridge, so keeping the DMI table narrow matters.
- The helper disables and re-enables the PCI device; callers must expect device state to be saved/restored around the operation and must not assume BAR mappings or bus mastering remain unaffected outside the reset flow.

## Test and Build Signals

- Built into `mwifiex_pcie.o` as `pcie_quirks.o` when `CONFIG_MWIFIEX_PCIE` is enabled.
- Compile coverage requires DMI and PCI declarations to be visible through the included headers.
- Runtime signals include probe logs of either "no quirks enabled" or "quirk reset_d3cold enabled", followed by D3cold/D0 transition logs during firmware reset on matched systems.
- Functional validation requires reset recovery on affected Surface systems and non-regression on systems with no DMI match.
