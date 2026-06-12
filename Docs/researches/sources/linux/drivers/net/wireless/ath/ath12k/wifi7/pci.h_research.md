# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/pci.h

## Purpose
This header declares the Wi-Fi 7 PCI driver lifecycle entry points.

## Important APIs/data structures
`int ath12k_wifi7_pci_init(void)` registers the Wi-Fi 7 PCI driver with the common ath12k PCI layer. `void ath12k_wifi7_pci_exit(void)` unregisters the Wi-Fi 7 PCI device family.

## Control flow
The header has no executable flow. It exposes init/exit hooks for module or family-level registration code to invoke during driver load and unload.

## Dependencies
There are no includes beyond the header guard and comments. The implementation in `pci.c` supplies the actual dependencies on Linux PCI and ath12k common code.

## Integration points
Common ath12k module initialization can include this header and call the Wi-Fi 7 PCI init/exit functions. Those functions register the device ID table and probe callback implemented in `pci.c`.

## Risks
The API is intentionally narrow; the main risk is lifecycle ordering. Calling exit without a matching init, or failing to call exit during unload, would leave registration state inconsistent in the common PCI layer.

## Test/build signals
Build checks that implementation symbols match these declarations. Runtime load/unload tests should confirm registration and unregistration happen cleanly.
