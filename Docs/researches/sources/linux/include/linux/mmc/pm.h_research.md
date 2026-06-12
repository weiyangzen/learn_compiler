# Research: sources/linux/include/linux/mmc/pm.h

## Purpose
This small header defines common MMC power-management flags shared between host controller drivers, MMC core code, SDIO core, and SDIO function drivers.

## Important APIs/data structures
- `mmc_pm_flag_t` is an unsigned integer bitmask for PM feature requests and capabilities.
- `MMC_PM_KEEP_POWER` requests preserving card power during system suspend.
- `MMC_PM_WAKE_SDIO_IRQ` requests host wakeup on SDIO interrupt assertion.

## Control flow
During suspend negotiation, host capabilities and function-driver requests are represented by these flags. The core can decide whether to keep a card powered and whether SDIO IRQ wake should be armed based on the intersection of requested and supported flags.

## Dependencies
The header has no functional dependencies beyond normal inclusion guards and base compiler types provided indirectly by including users.

## Integration points
`host.h` stores supported PM capabilities in `mmc_host::pm_caps` and requested runtime state in `mmc_host::pm_flags`. `sdio_func.h` exposes `sdio_get_host_pm_caps()` and `sdio_set_host_pm_flags()` using `mmc_pm_flag_t`.

## Risks
These flags cross multiple abstraction layers; a host that advertises unsupported wake or keep-power behavior can break suspend/resume or lose SDIO device state. Function drivers must not assume flags are accepted without checking host capability.

## Test/build signals
Build SDIO and MMC PM users. Runtime coverage should include suspend/resume with SDIO devices that require retained power, SDIO wake IRQ assertion, hosts that cannot keep power, and non-SDIO cards where these flags should be ignored or rejected.
