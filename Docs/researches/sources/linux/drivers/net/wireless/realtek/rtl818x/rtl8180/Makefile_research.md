# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8180/Makefile

## Purpose
This Makefile defines the RTL8180/RTL8185/RTL8187SE PCI module composition.

## Important APIs/Data Structures
- `rtl818x_pci-objs` links `dev.o`, `rtl8225.o`, `sa2400.o`, `max2820.o`, `grf5101.o`, and `rtl8225se.o` into one module object.
- `obj-$(CONFIG_RTL8180) += rtl818x_pci.o` enables the module.
- `ccflags-y += -I $(src)/..` adds the shared rtl818x include directory for headers such as `rtl818x.h`.

## Control Flow
When `CONFIG_RTL8180` is enabled, Kbuild compiles each listed object and links them into `rtl818x_pci.o`.

## Dependencies
The object list depends on all named C files existing in this directory and on shared headers one directory above. Kconfig supplies `CONFIG_RTL8180`.

## Integration Points
- `dev.c` is the PCI/mac80211 driver core.
- RF modules (`rtl8225.c`, `sa2400.c`, `max2820.c`, `grf5101.c`, `rtl8225se.c`) provide `struct rtl818x_rf_ops` implementations selected by EEPROM/RF detection.

## Risks
- Removing a radio frontend object can break devices whose EEPROM selects that RF type.
- Include path changes can break shared CSR definitions.
- The module object name differs from the config symbol and must stay aligned with module metadata expectations.

## Test/Build Signals
- `CONFIG_RTL8180=m` should compile and link `rtl818x_pci.o`.
- Link errors usually indicate missing RF ops symbols or shared header path issues.
