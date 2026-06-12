# Research: sources/linux/include/linux/nsc_gpio.h

## Purpose
`nsc_gpio.h` defines a small abstraction layer for National Semiconductor GPIO devices with shared character-device file operations. It lets related chip drivers provide low-level register access while reusing common read, write, and dump behavior.

## Important APIs/Data Structures
- `struct nsc_gpio_ops` holds driver ownership, GPIO configuration, dump, get, set, change, and current-state callbacks plus a `struct device *` for diagnostics.
- `nsc_gpio_write()` and `nsc_gpio_read()` are common file-operation helpers.
- `nsc_gpio_dump()` emits state through the low-level callback set.

## Control Flow
Chip-specific drivers populate `nsc_gpio_ops` with accessors for a pin minor number. The shared read/write paths parse user interaction at the file level and call the configured low-level operations to inspect, set, or toggle GPIO state.

## Dependencies
The header uses kernel file-operation types, `struct module`, `struct file`, user pointers, and `struct device`; those are expected to be available through including code or surrounding kernel headers. It is designed for GEODE and PC-8736x style GPIO implementations.

## Integration Points
Low-level drivers such as `scx200_gpio` and `pc8736x_gpio` can bind their chip-specific access functions to this common interface. The shared helpers integrate with character device nodes and `dev_dbg()` logging.

## Risks
The callback ABI passes unsigned minor numbers directly to low-level drivers, so minor-to-pin validation belongs in the implementation. Missing callbacks can produce null dereferences if a driver registers an incomplete ops table. User I/O paths must preserve copy-to/from-user safety in the implementation.

## Test/Build Signals
Build signals are successful compilation of the chip drivers that include this header. Runtime tests should verify read, write, toggle, dump, and invalid minor handling on supported NSC GPIO hardware or emulated register backends.
