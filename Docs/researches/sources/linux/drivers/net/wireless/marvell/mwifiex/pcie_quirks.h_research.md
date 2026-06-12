# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/pcie_quirks.h

## Purpose

`pcie_quirks.h` is the small public interface between the mwifiex PCIe driver and its platform quirk implementation. It defines the D3cold firmware-reset quirk bit and declares the quirk initialization and reset helper functions.

## Important APIs and Data Structures

- `QUIRK_FW_RST_D3COLD` is bit 0 in `pcie_service_card.quirks`. It means firmware reset should power-cycle the device through PCI D3cold.
- `mwifiex_initialize_quirks(struct pcie_service_card *card)` initializes the card's quirk bitmask from platform data in `pcie_quirks.c`.
- `mwifiex_pcie_reset_d3cold_quirk(struct pci_dev *pdev)` performs the D3cold reset sequence for a PCI function and its upstream bridge.
- The header includes `pcie.h`, which supplies `struct pcie_service_card`, `struct pci_dev`, and the storage field that receives quirk bits.

## Control Flow

The header itself has no runtime logic. It lets `pcie.c` call quirk code without knowing the DMI table details. The intended flow is probe-time initialization through `mwifiex_initialize_quirks()`, followed by reset-time conditional execution of `mwifiex_pcie_reset_d3cold_quirk()` when `card->quirks` contains `QUIRK_FW_RST_D3COLD`.

## Dependencies

- Depends on `pcie.h` for PCIe card state and PCI types.
- Depends on `BIT()` from Linux headers transitively included by `pcie.h`.
- The declarations are implemented by `pcie_quirks.c`.

## Integration Points

- Included by `pcie.c` to initialize quirks during probe and run the reset workaround during PCI reset preparation.
- Included by `pcie_quirks.c` to keep function definitions aligned with their declarations.
- The quirk bit is stored in `struct pcie_service_card`, so this header is part of the contract between the platform-detection file and the main PCIe transport file.

## Risks

- There is no include guard in this header. Current usage is simple, but repeated inclusion in a larger translation unit would rely on harmless duplicate declarations and macro redefinition behavior.
- Defining the quirk bit here means any additional quirk bits must avoid collisions and remain synchronized with uses of `card->quirks`.
- Because `pcie.h` is included directly, this small interface also pulls in the larger PCIe driver state dependency.

## Test and Build Signals

- Compile coverage comes from both `pcie.o` and `pcie_quirks.o` in the PCIe module build.
- A missing or mismatched declaration should surface as a build error in `pcie.c` or `pcie_quirks.c`.
- Runtime validation is indirect: probe should initialize `card->quirks`, and reset preparation should call the D3cold helper only when the bit is present.
