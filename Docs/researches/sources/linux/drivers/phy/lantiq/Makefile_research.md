# Research: sources/linux/drivers/phy/lantiq/Makefile

## Purpose
This Makefile maps Lantiq PHY Kconfig symbols to object files.

## Important APIs/Data Structures
The mappings are `PHY_LANTIQ_RCU_USB2` to `phy-lantiq-rcu-usb2.o` and `PHY_LANTIQ_VRX200_PCIE` to `phy-lantiq-vrx200-pcie.o`.

## Control Flow
During kbuild, enabled tristate symbols include the corresponding object as built-in or module output.

## Dependencies
The Makefile depends on the symbols declared in Lantiq Kconfig and matching source files in the directory.

## Integration Points
It links Lantiq platform PHY configuration to the parent PHY build.

## Risks
Only two objects are present; any future Lantiq PHY source requires an explicit Makefile addition. Symbol/source renames must remain synchronized.

## Test/Build Signals
Build signals are successful compilation of the two objects when their symbols are enabled.
