# Research: sources/linux/drivers/mtd/nand/raw/denali_pci.c

## Purpose

This file implements the PCI front end for the shared Denali NAND controller core. It supports Intel CE4100 and Moorestown-era PCI IDs, maps PCI resources to Denali register and host windows, supplies fixed clock rates and PCI ECC capabilities, creates a chip spanning all detected banks, and delegates common operation to `denali.c`.

## Important APIs/Data Structures

- `denali_pci_ids` matches Intel PCI device IDs `0x0701` and `0x0809`, with driver data distinguishing CE4100 from MRST resource layout.
- `NAND_ECC_CAPS_SINGLE(denali_pci_ecc_caps, denali_calc_ecc_bytes, 512, 8, 15)` defines PCI ECC capability choices.
- `denali_pci_probe` is the main setup path; `denali_pci_remove` delegates cleanup to `denali_remove`.
- The driver uses a directly allocated `struct denali_controller` and a `struct denali_chip` sized for `denali->nbanks`.

## Control Flow

Probe allocates a Denali controller, enables the PCI device with managed PCI helpers, chooses register and memory BAR base/lengths according to the matched Intel platform, enables bus mastering, fills device, IRQ, ECC caps, and fixed 50 MHz/200 MHz clock rates, requests all PCI regions, maps the CSR register window and host data window, and calls `denali_init`. After the core determines bank count, probe allocates a Denali chip with one selector per bank, requests maximum ECC strength, assigns banks sequentially, calls `denali_chip_init`, and stores the controller as PCI driver data.

Removal fetches the controller from PCI drvdata and calls `denali_remove`.

## Dependencies

The file depends on PCI device support, managed PCI enable/region helpers, MMIO mapping, raw NAND ECC cap helpers, and the shared Denali core/header. It assumes fixed Denali core and bus clock rates for the supported PCI hardware.

## Integration Points

- Registers as PCI driver `denali-nand-pci`.
- Supplies one MTD NAND chip covering all Denali banks detected by the core.
- Uses `NAND_ECC_MAXIMIZE_STRENGTH` to bias the NAND core toward strongest supported ECC.
- Shares all actual command, ECC, DMA, IRQ, and MTD behavior with `denali.c`.

## Risks

- CE4100 resource handling sets `mem_len` from BAR1 while `mem_base` is BAR0, which is unusual and should be verified against hardware layout.
- Fixed clock rates are assumed; wrong rates affect Denali timing setup.
- The PCI front end does not set `DENALI_CAP_DMA_64BIT` or hardware ECC fixup flags, so it follows the older/default core paths.
- All banks are grouped into one chip; unusual hardware wiring with fewer chip-selects or nonsequential banks would not be represented.

## Test/Build Signals

- Build coverage requires PCI and Denali core support.
- Probe success requires matching Intel device IDs, PCI enablement, region request, CSR and host mappings, `denali_init`, chip allocation, NAND scan, and MTD registration.
- Runtime tests should cover bank enumeration, sequential bank assignment, ECC strength maximization, DMA/PIO page transfers through the Denali core, and clean remove.
