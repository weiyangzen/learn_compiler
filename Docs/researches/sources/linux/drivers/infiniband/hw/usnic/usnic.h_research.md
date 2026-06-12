# Research: sources/linux/drivers/infiniband/hw/usnic/usnic.h

## Purpose
This header centralizes basic identity constants for the Cisco usNIC verbs driver.

## Important APIs/Data Structures
It defines `DRV_NAME` as `usnic_verbs`, the Cisco VIC user-space NIC PCI device ID `PCI_DEVICE_ID_CISCO_VIC_USPACE_NIC`, and version strings `DRV_VERSION` and `DRV_RELDATE`.

## Control Flow
There is no runtime control flow. The constants are consumed by module metadata, PCI matching, debugfs build information, and logging prefixes.

## Dependencies
The header has no includes of its own. It is included by logging, debugfs, and main driver code that need shared names and IDs.

## Integration Points
`usnic_ib_main.c` uses the PCI device ID in its PCI ID table and the driver/version strings in module initialization. `usnic_debugfs.c` reports the version and release date. `usnic_log.h` uses `DRV_NAME` in printk prefixes.

## Risks
Changing `DRV_NAME` changes module/debugfs/log identity. Changing the PCI ID can make probe stop matching supported VFs or match the wrong device. Version constants are informational but used by diagnostics.

## Test/Build Signals
Compile-time signal is successful inclusion by all usNIC files. Runtime signals include PCI probe matching Cisco VIC usNIC devices and debugfs `build-info` showing the expected version/date.
