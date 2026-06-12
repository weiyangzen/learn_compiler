# Research: sources/linux/drivers/net/phy/mdio_bus.c

## Purpose

This file implements the MDIO transfer helper layer: lookup of registered devices on a bus, locked and unlocked Clause 22/Clause 45 reads and writes, read-modify-write helpers, tracepoint emission, and per-address bus statistics accounting.

## Important APIs and Data Structures

- `mdiobus_get_phy()` returns a `struct phy_device *` for a registered MDIO address when the mapped device is flagged as a PHY.
- `mdiobus_is_registered_device()` reports whether `bus->mdio_map[addr]` contains any MDIO device.
- `__mdiobus_read()`, `__mdiobus_write()`, `__mdiobus_c45_read()`, and `__mdiobus_c45_write()` are unlocked transfer primitives. Callers must already hold `bus->mdio_lock`.
- `mdiobus_read()`, `mdiobus_write()`, `mdiobus_c45_read()`, and `mdiobus_c45_write()` take the bus lock around the corresponding unlocked primitive.
- Nested variants such as `mdiobus_read_nested()` and `mdiobus_c45_write_nested()` use nested mutex locking for contexts that already sit under another MDIO-related lock.
- `__mdiobus_modify_changed()`, `mdiobus_modify()`, `mdiobus_modify_changed()`, `mdiobus_c45_modify()`, and `mdiobus_c45_modify_changed()` implement register update helpers.
- `mdiobus_stats_acct()` updates `struct mdio_bus_stats` counters for transfers, errors, reads, and writes with `u64_stats` synchronization.

## Control Flow

Lookup helpers first validate address range and read `bus->mdio_map`. PHY lookup additionally checks `MDIO_DEVICE_FLAG_PHY` before returning the containing `struct phy_device`.

Each unlocked read/write helper asserts that `bus->mdio_lock` is held, rejects addresses at or beyond `PHY_MAX_ADDR`, dispatches through the bus driver's `read`, `write`, `read_c45`, or `write_c45` callback, emits `trace_mdio_access()`, and accounts the result in per-address stats. If the bus lacks the requested access method, the helper returns `-EOPNOTSUPP`.

Locked helpers wrap the unlocked primitives in `mutex_lock()`/`mutex_unlock()` on `bus->mdio_lock`. Nested helpers use `mutex_lock_nested()` with `MDIO_MUTEX_NESTED`. Modify helpers read the old value, compute `(old & ~mask) | set`, skip writes when unchanged, and return either error, zero for no change, or one for changed variants.

## Dependencies

The file depends on `<linux/phy.h>` for `struct mii_bus`, `struct phy_device`, and MDIO constants; trace events from `<trace/events/mdio.h>`; and kernel locking/statistics primitives. It assumes the bus provider initialized `mdio_lock`, access callbacks, and per-address statistics before normal traffic begins.

## Integration Points

- PHY drivers and core phylib code use these helpers for all standard MDIO register access.
- MDIO bus controller drivers supply the low-level `mii_bus` callback functions invoked here.
- Tracepoints expose MDIO transactions for debugging and performance analysis.
- The bus provider exposes statistics groups that are populated by `mdiobus_stats_acct()`.

## Risks

- Calling `__mdiobus_*` helpers without holding `bus->mdio_lock` violates lockdep expectations and can race bus transactions.
- Calling locked helpers from interrupt context is unsafe; comments explicitly state these functions must not be called from interrupt context.
- Address validation rejects `addr >= PHY_MAX_ADDR`; callers must validate negative addresses before entry where applicable.
- Missing bus access callbacks return `-EOPNOTSUPP`, so mixed Clause 22/Clause 45 controllers need to advertise only supported operations.

## Test and Build Signals

Build signals include successful compilation with MDIO tracepoints and exported symbols. Runtime signals include correct trace entries for reads and writes, nonzero per-address read/write counters under sysfs bus statistics, error counters increasing on failed controller operations, lockdep staying quiet for unlocked helper callers, and correct behavior for no-change versus changed read-modify-write paths.
