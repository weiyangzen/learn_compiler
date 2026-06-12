# Research: sources/linux/drivers/misc/open-dice.c

## Purpose
Exposes an Open Profile for DICE reserved-memory region through a read-only mmap-capable misc device and allows userspace to wipe the region.

## Important APIs/Data Structures
`struct open_dice_drvdata` stores the reserved-memory descriptor, mutex, misc device, and generated device name. File operations are `open_dice_read()`, `open_dice_write()`, and `open_dice_mmap_prepare()`. Probe/remove are `open_dice_probe()` and `open_dice_remove()`.

## Control Flow
Probe looks up reserved memory from the device tree node, validates size and page alignment, allocates driver data, names `/dev/open-diceN`, and registers a `0600` misc device. Reads return the region size as an `unsigned long`. Writes remap the reserved region write-combining, zero it under a mutex, and consume the user buffer. Mmap preparation rejects shared writable mappings, clears future write permission for shared mappings, sets write-combine/DONTCOPY/DONTDUMP, and maps the reserved memory.

## Dependencies
Depends on platform devices, OF reserved memory, misc devices, memory remapping, VMA descriptor mmap helpers, and basic user buffer helpers.

## Integration Points
Matched by `compatible = "google,open-dice"`. Userspace obtains the size via read, maps the memory for inspection, and triggers zeroization by writing to the device.

## Risks
The kernel does not interpret or authenticate the DICE contents. Wipe uses `devm_memremap()` with `misc.this_device`, so probe must have completed misc registration before writes occur. Access mode `0600` is the main local protection boundary.

## Test/Build Signals
Runtime tests should cover optional absence returning success from module init, device creation from a reserved-memory node, read size correctness, mmap protection rejection, and wipe visibility across mappings.
