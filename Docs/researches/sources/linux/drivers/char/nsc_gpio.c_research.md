# Research: sources/linux/drivers/char/nsc_gpio.c

## Purpose
Implements shared VFS-facing helpers for National Semiconductor GPIO char drivers. It does not own hardware discovery itself; instead it provides common read/write/debug behavior over an abstract `struct nsc_gpio_ops`.

## Important APIs/Data Structures
- `nsc_gpio_write()`: parses one-character commands from userspace (`0`, `1`, `O/o`, `T/t`, `P/p`, `v`) and translates them into GPIO set/configure operations.
- `nsc_gpio_read()`: returns the current pin state as ASCII `0` or `1`.
- `nsc_gpio_dump()`: logs decoded configuration state for a pin using callbacks from `struct nsc_gpio_ops`.
- `struct nsc_gpio_ops`: expected callback contract for chip-specific drivers (`gpio_config`, `gpio_get`, `gpio_set`, `gpio_current`, `gpio_dump`, device pointer).

## Control Flow
- Chip-specific `.open` handlers store a `struct nsc_gpio_ops *` in `file->private_data`.
- `nsc_gpio_read()` and `nsc_gpio_write()` recover the current minor number with `iminor()` and dispatch operations through those callbacks.
- Invalid command characters are counted across the full write buffer and converted to `-EINVAL` only after the whole string is processed.

## Dependencies
- Depends on chip backends to supply hardware operations through `struct nsc_gpio_ops`.
- Uses `dev_dbg`, `dev_info`, and `dev_err` on the backend-supplied `struct device`.

## Integration Points
- Exported symbols are consumed by `scx200_gpio.c` and `pc8736x_gpio.c` in this subset.
- Encodes a text-based user ABI shared by both GPIO drivers, so command semantics must stay consistent across implementations.

## Risks
- No internal locking is performed here; concurrency and hardware serialization are delegated to backend implementations.
- The write ABI is extremely permissive and character-driven, so accidental userspace writes can reconfigure pins.
- `nsc_gpio_dump()` exposes configuration state through logs rather than read data, which is useful for debugging but not structured.

## Test/Build Signals
- Build signal is the three exported helpers: `nsc_gpio_write`, `nsc_gpio_read`, and `nsc_gpio_dump`.
- No local tests are present; confidence depends on chip drivers wiring correct callbacks and on manual userspace interaction.
