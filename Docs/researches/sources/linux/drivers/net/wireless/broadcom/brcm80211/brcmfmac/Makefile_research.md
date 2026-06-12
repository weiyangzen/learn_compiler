# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Makefile

## Purpose
This Makefile assembles the `brcmfmac` FullMAC driver from common core objects plus optional protocol, bus, debug, tracing, firmware-vendor, OF, DMI, and ACPI support.

## Important APIs/Data Structures
The core `brcmfmac-objs` list includes cfg80211 integration, chip, firmware I/O, event handling, P2P, protocol dispatch, common/core code, firmware handling, firmware vendor support, feature detection, BT coexistence, vendor commands, PNO, and XTLV helpers. Conditional object groups add BCDC/FWSIGNAL, MSGBUF rings, SDIO/BCMSDH, USB, PCIe, debug, tracepoint, OF, DMI, and ACPI files.

## Control Flow
Kbuild creates `brcmfmac.o` when `CONFIG_BRCMFMAC` is selected and appends objects according to enabled symbols. If brcmfmac is a module, vendor plugins under `wcc/`, `cyw/`, and `bca/` are built as modules; otherwise their core objects are linked into brcmfmac.

## Dependencies
The Makefile depends on brcmfmac Kconfig symbols plus generic `CONFIG_OF`, `CONFIG_DMI`, and `CONFIG_ACPI`. Include paths expose the brcmfmac directory and shared brcm80211 include directory.

## Integration Points
This file links the protocol and bus files covered in this work item into the larger FullMAC driver. It also controls whether BCA firmware-vendor operations are built as a plugin module or statically linked.

## Risks
Object ordering matters for initialization and symbol availability. Module versus built-in vendor handling changes how firmware vendor ops are registered. Missing conditional objects can leave protocol function pointers unresolved or bus registration unavailable.

## Test/Build Signals
Build `brcmfmac` as built-in and module with combinations of SDIO, USB, PCIe, debug, tracing, OF, DMI, and ACPI. Confirm BCA/CYW/WCC plugin behavior matches module versus built-in configuration.
