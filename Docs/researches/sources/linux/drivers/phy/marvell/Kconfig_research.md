# Research: sources/linux/drivers/phy/marvell/Kconfig

## Purpose
This Kconfig file declares Marvell PHY options for Armada, Berlin, MVEBU, PXA, and MMP3 PHY drivers, including the two listed source files for Armada 375 USB cluster and Armada 38x COMPHY.

## Important APIs/Data Structures
Relevant symbols include `ARMADA375_USBCLUSTER_PHY`, `PHY_MVEBU_A38X_COMPHY`, and additional Marvell PHY options such as Berlin SATA/USB, MVEBU A3700/CP110 COMPHY and UTMI, MVEBU SATA, PXA USB/HSIC, and MMP3 USB/HSIC. Most options select `GENERIC_PHY`; some require `HAVE_ARM_SMCCC`, `USB_COMMON`, reset controller support, OF, or `HAS_IOMEM`.

## Control Flow
Kconfig exposes platform-specific options based on architecture and `COMPILE_TEST`. Enabled symbols are consumed by the Marvell PHY Makefile to compile the corresponding object files.

## Dependencies
Dependencies vary by SoC family: Armada/MVEBU entries generally depend on `ARCH_MVEBU` or related machine symbols plus OF; PXA/MMP entries depend on their platform symbols or broad MMIO support. `ARMADA375_USBCLUSTER_PHY` defaults to enabled for `MACH_ARMADA_375`.

## Integration Points
The symbols control availability of Generic PHY providers for Marvell USB, SATA, Ethernet/COMPHY, PCIe, and HSIC consumers. The directory Makefile maps each symbol to object files.

## Risks
Many symbols share the same directory but have different architecture assumptions; compile-test coverage varies. Default-y behavior for Armada 375 can include the driver automatically on matching platforms. Help text does not document required phandle arguments or compatible strings.

## Test/Build Signals
Build verification should enable key symbols, especially `ARMADA375_USBCLUSTER_PHY` and `PHY_MVEBU_A38X_COMPHY`, and confirm their objects compile under target and compile-test configurations.
