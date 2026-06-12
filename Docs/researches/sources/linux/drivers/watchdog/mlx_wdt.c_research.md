# Research: sources/linux/drivers/watchdog/mlx_wdt.c

## Purpose
Mellanox/NVIDIA platform watchdog driver using mlxreg-core register maps. It supports several watchdog register formats, main/aux watchdog identities, bootstatus detection, timeout programming, and time-left reads.

## Important APIs/data structures
- `struct mlxreg_wdt` stores watchdog_device, regmap, mlxreg core data, register offsets/masks, timeout type, and identity information.
- Type-specific watchdog ops distinguish hardware that supports get_timeleft from hardware that does not.
- `mlxreg_wdt_config()` derives max timeout and operations from platform data.
- `mlxreg_wdt_check_card_reset()` sets bootstatus from reset cause register data.

## Control flow
Probe gets mlxreg platform data and regmap from the parent, allocates state, configures register offsets/masks and max timeout by type, initializes timeout, sets nowayout behavior, checks bootstatus, and registers. Start writes enable/action bits through regmap. Stop clears enable. Ping writes the reset/keepalive bit. Set-timeout converts seconds to register units, handling hardware scaling and type-specific masks. Get-timeleft reads the counter register when supported and converts to seconds.

## Dependencies
Depends on Mellanox mlxreg-core platform data, regmap, platform driver infrastructure, watchdog core, and register masks supplied by board data.

## Integration points
Binds as platform driver `mlx-wdt`. It can expose main or auxiliary watchdog identity based on mlxreg data and integrates with platform reset-cause registers.

## Risks
Register offsets/masks are data-driven; incorrect platform data can write wrong hardware bits. Timeout format differs by type and max range. Some types lack get-timeleft support. Bootstatus detection depends on reset-cause register semantics.

## Test/build signals
Build with mlxreg-core, regmap, and watchdog support. Runtime tests should cover platform-data parsing, type1/type2/type3 timeout ranges, start/stop/ping regmap writes, bootstatus detection, and time-left reads where available.
