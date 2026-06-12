# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/Kconfig

## Purpose
This Kconfig fragment defines the Broadcom FullMAC WLAN driver and its bus/protocol feature selections.

## Important APIs/Data Structures
Symbols are `BRCMFMAC`, `BRCMFMAC_PROTO_BCDC`, `BRCMFMAC_PROTO_MSGBUF`, `BRCMFMAC_SDIO`, `BRCMFMAC_USB`, and `BRCMFMAC_PCIE`. SDIO and USB select BCDC protocol and firmware loading; PCIe selects MSGBUF protocol and firmware loading. The base driver depends on `CFG80211` and selects `BRCMUTIL`.

## Control Flow
Users select the base FullMAC driver, then select at least one bus interface. The bus choices select the transport protocol symbols used by the Makefile to include protocol code.

## Dependencies
SDIO depends on MMC being built-in or compatible with the brcmfmac build, USB depends similarly on USB, and PCIe depends on PCI. All bus modes depend on `BRCMFMAC`.

## Integration Points
`brcmfmac/Makefile` consumes these symbols to add SDIO, USB, PCIe, BCDC, and MSGBUF objects. Runtime bus registration functions are only built when their corresponding bus symbols are enabled.

## Risks
Selecting `BRCMFMAC` without any bus interface yields the core module without usable hardware transport. Built-in/module dependency expressions are important so a built-in brcmfmac does not depend on a module-only bus core. Protocol selection must match bus capabilities.

## Test/Build Signals
Build SDIO-only, USB-only, PCIe-only, and combined configurations. Validate BCDC objects appear for SDIO/USB and MSGBUF objects appear for PCIe.
