# Research: sources/linux/drivers/mtd/maps/lantiq-flash.c

## Purpose
`lantiq-flash.c` is an OF platform map driver for NOR flash attached to the Lantiq external bus unit, including address-swapping workarounds needed when PCI endianness swapping is enabled.

## Important APIs/Data Structures
`struct ltq_mtd` stores the resource, `mtd_info`, and `map_info`. Custom map operations `ltq_read16()`, `ltq_write16()`, `ltq_copy_from()`, and `ltq_copy_to()` serialize bus access with `ebu_lock`. `map_priv_1` distinguishes probing mode from normal mode.

## Control Flow
Probe allocates private state, maps the flash resource, allocates/fills `map_info`, sets custom 16-bit operations, probes CFI with address XOR active, then switches to normal mode and swizzles CFI unlock addresses. It sets the MTD parent and OF node, then registers the device. Remove unregisters and destroys the map.

## Dependencies
The driver depends on Lantiq SoC support, OF matching for `lantiq,nor`, MTD CFI internals, platform resources, and the shared `ebu_lock`.

## Integration Points
It is a platform driver named `ltq-nor` and registers a CFI MTD device using OF partition data via normal MTD registration.

## Risks
The source dereferences `ltq_mtd->map` before allocating it in the shown probe sequence, which is a serious bug if present in this tree. Address-swapping logic is tightly coupled to CFI unlock addresses and Lantiq bus behavior.

## Test/Build Signals
Build is gated by `CONFIG_MTD_LANTIQ`. Runtime logs show probing failure, partition registration failure, and OF/platform resource mapping failures.
