# Research: sources/linux/drivers/phy/broadcom/Kconfig

## Purpose
This Kconfig fragment defines the selectable PHY drivers for Broadcom platforms, covering BCM63xx USBH, Cygnus PCIe, Stingray USB/PCIe, Kona USB2, Northstar USB2/USB3, Northstar2 PCIe/USB DRD, Broadcom SATA, and Broadcom STB USB.

## Important APIs/Data Structures
The main symbols are `PHY_BCM63XX_USBH`, `PHY_CYGNUS_PCIE`, `PHY_BCM_SR_USB`, `BCM_KONA_USB2_PHY`, `PHY_BCM_NS_USB2`, `PHY_BCM_NS_USB3`, `PHY_NS2_PCIE`, `PHY_NS2_USB_DRD`, `PHY_BRCM_SATA`, `PHY_BRCM_USB`, and `PHY_BCM_SR_PCIE`. Most select `GENERIC_PHY`; some add `EXTCON`, `MFD_SYSCON`, `PHYLIB`, or `SOC_BRCMSTB`.

## Control Flow
Kconfig presents a Broadcom PHY menu and gates each symbol by architecture, OF, HAS_IOMEM, MDIO/PHYLIB, or compile-test conditions. Defaults are enabled for selected Broadcom architectures in some cases, making platform builds include the expected PHY support automatically.

## Dependencies
Dependencies include `ARCH_BCM_CYGNUS`, `ARCH_BCM_IPROC`, `ARCH_BRCMSTB`, `ARCH_BCMBCA`, `BMIPS_GENERIC`, `COMPILE_TEST`, `OF`, `HAS_IOMEM`, `PHYLIB`, and `MDIO_BUS_MUX_BCM_IPROC`.

## Integration Points
These symbols are consumed by the Broadcom PHY Makefile to build the matching driver objects. The selected features also align with APIs used in the source files, such as extcon for NS2 USB DRD and MDIO for NS/NS2 PHYs.

## Risks
Incorrect dependencies can either hide drivers for valid platforms or permit compile-test combinations that miss required support. Several options default to platform architecture symbols, so dependency drift affects default kernel configurations.

## Test/Build Signals
Signals include Kconfig visibility under the correct architecture, successful `allyesconfig` or platform builds, and object inclusion matching the adjacent Makefile.
