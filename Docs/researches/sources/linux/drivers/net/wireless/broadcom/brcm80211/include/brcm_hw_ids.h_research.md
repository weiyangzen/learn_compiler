# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/include/brcm_hw_ids.h

## Purpose
This header centralizes Broadcom and Cypress wireless vendor, chipcommon, USB, PCIe, and brcmsmac-specific hardware ID constants.

## Important APIs/Data Structures
It defines vendor IDs such as Broadcom, LG, Linksys, Cypress, and Broadcom PCIe. It lists many chipcommon chip IDs (`BRCM_CC_*`, `CY_CC_*`), USB device IDs, PCIe device IDs, and legacy brcmsmac D11 device/chip IDs such as BCM4313 and BCM43224.

There are no functions or structures; the file is a constant registry.

## Control Flow
There is no runtime control flow. Probe tables, chip-detection code, and feature-selection logic compare discovered bus or chip IDs against these macros.

## Dependencies
It includes Linux PCI and SDIO ID headers for standard vendor definitions such as `PCI_VENDOR_ID_BROADCOM`.

## Integration Points
Broadcom USB, PCIe, SDIO, fullmac, and softmac drivers include these constants in device ID tables, chipcommon detection, and chip-specific branches. In this subset, `pmu.c` and brcmsmac chip matching are examples of ID-driven behavior.

## Risks
Hardware IDs are external contracts; incorrect values prevent device probe or select the wrong chip-specific behavior. Some values are decimal and others hexadecimal, so edits must preserve actual numeric identity rather than style. Adding new supported hardware requires updating all relevant probe tables, not only this registry.

## Test/Build Signals
Build drivers that include the header and inspect generated module aliases or PCI/USB/SDIO match tables. Runtime signals are successful probe on listed devices and correct chip-specific branches for BCM4313/43224/43225 and newer Broadcom/Cypress IDs.
