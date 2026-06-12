# Research: sources/linux/drivers/net/dsa/mv88e6xxx/phy.c

## Purpose
`phy.c` implements PHY register access wrappers and PHY Polling Unit coordination for mv88e6xxx switches. It provides direct, Clause 45, paged, and PPU-protected PHY access and initializes/destroys delayed PPU re-enable state.

## Important APIs/data structures
Public functions include raw 6165 accessors, generic `mv88e6xxx_phy_read()`, `mv88e6xxx_phy_write()`, Clause 45 read/write wrappers, paged read/write helpers, PPU-protected 6185 read/write helpers, and lifecycle functions `mv88e6xxx_phy_init()`, `mv88e6xxx_phy_destroy()`, and `mv88e6xxx_phy_setup()`. It uses `chip->ppu_mutex`, `chip->ppu_timer`, `chip->ppu_work`, and `chip->ppu_disabled`.

## Control flow
Generic PHY access resolves the default MDIO bus, verifies the relevant chip op exists, and calls it with the PHY address. Paged access writes the page register, performs the requested read/write, and restores the copper page; register 22 itself is rejected. PPU-protected access locks `ppu_mutex`, disables the PPU if active or cancels a pending re-enable timer, performs raw access, then schedules a 10 ms timer to re-enable the PPU. Timer callback schedules work; work tries to lock the PPU mutex under the register lock and re-enables the PPU if possible.

## Dependencies
The file depends on Linux MDIO/module APIs, `chip.h`, `phy.h`, default MDIO bus lookup, base mv88e6xxx read/write, and chip ops for PHY/PPU access.

## Integration points
MDIO bus read/write callbacks and switch setup use these helpers. Older chips use the PPU-protected read/write functions in their ops. `mv88e6xxx_phy_setup()` enables PPU during setup, while init/destroy manage mutex/timer/work state only for chips with both PPU enable and disable ops.

## Risks
Paged writes write the page register twice before the target register write; this is harmless but redundant unless a side effect is expected. PPU re-enable is delayed and best-effort; if work cannot acquire the mutex it leaves the PPU disabled until a later access path. Callers must avoid accessing page register 22 through paged helpers. Missing default MDIO bus or chip ops returns `-EOPNOTSUPP`.

## Test/build signals
Runtime signals include PHY register reads/writes succeeding through the default bus, paged reads restoring copper page, PPU disable/enable transitions around accesses on older chips, no timer/work use-after-free during teardown, and Clause 45 access returning unsupported on chips without ops.
