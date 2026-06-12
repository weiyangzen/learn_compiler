# Research: sources/linux/drivers/net/ethernet/freescale/dpaa/dpaa_eth_sysfs.c

## Purpose
This file creates read-only sysfs attributes for DPAA Ethernet devices, exposing hardware-facing identifiers useful for inspection and debugging.

## Important APIs/Data Structures
- `dpaa_eth_show_addr()` reports the MAC device resource start address or `"none"`.
- `dpaa_eth_show_fqids()` walks `priv->dpaa_fq_list` and groups contiguous FQIDs by `dpaa_fq_type`.
- `dpaa_eth_show_bpids()` reports the configured BMan buffer pool ID.
- `dpaa_eth_attrs[]` defines `device_addr`, `fqids`, and `bpids`.
- `dpaa_eth_sysfs_init()` and `dpaa_eth_sysfs_remove()` are exported to the main driver through `dpaa_eth.h`.

## Control Flow
Probe calls `dpaa_eth_sysfs_init()` after successful netdev registration. The init helper creates each sysfs file and rolls back already-created files on failure. Reads call the corresponding show function and format values from `dpaa_priv`. Remove calls `dpaa_eth_sysfs_remove()` to delete all attributes.

## Dependencies
The file depends on netdev-to-device conversion, `dpaa_priv`, `dpaa_fq`, `mac_device`, and device attribute APIs. It includes `dpaa_eth.h` and `mac.h`.

## Integration Points
The sysfs files hang off the netdev device and expose the FMan resource, QMan FQIDs, and BMan BPIDs created by `dpaa_eth.c`. They are debugging/diagnostic surfaces rather than control paths.

## Risks
- `dpaa_eth_show_fqids()` uses pointer equality on string literals to group types, which works for local literals but is a fragile pattern.
- The formatting uses `sprintf()` in several places and assumes the output fits in a sysfs page.
- The functions assume the netdev private data remains live while sysfs attributes exist, so create/remove order must match netdev lifetime.

## Test/Build Signals
Build signals are successful linkage of `dpaa_eth_sysfs_init()` and remove helpers into `fsl_dpa.o`. Runtime signals are visible readable files `device_addr`, `fqids`, and `bpids` under the DPAA netdev sysfs directory and no "Error creating sysfs file" probe messages.
