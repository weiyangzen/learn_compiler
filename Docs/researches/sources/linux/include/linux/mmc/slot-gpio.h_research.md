# Research: sources/linux/include/linux/mmc/slot-gpio.h

## Purpose
This header declares generic GPIO helper APIs for MMC/SD slot card-detect and write-protect signals. It lets host drivers use common GPIO descriptor handling instead of open-coding slot GPIO logic.

## Important APIs/data structures
- `mmc_gpio_get_ro()` reads write-protect state for a host.
- `mmc_gpio_get_cd()` reads card-detect state for a host.
- `mmc_gpio_set_cd_irq()` records the card-detect IRQ number.
- `mmc_gpiod_request_cd()` and `mmc_gpiod_request_ro()` request card-detect and read-only GPIO descriptors with connection ID, index, active-level/debounce options.
- `mmc_gpiod_set_cd_config()` applies card-detect GPIO configuration.
- `mmc_gpio_set_cd_wake()` toggles wakeup for card-detect IRQs.
- `mmc_gpiod_request_cd_irq()` requests the card-detect IRQ.
- `mmc_host_can_gpio_cd()` and `mmc_host_can_gpio_ro()` report whether GPIO-backed detection/write-protect is available.

## Control flow
A host driver requests CD/RO GPIOs during probe, optionally configures debounce and active level, and registers a CD IRQ. During detection or write-protect queries, the core or host calls the getter helpers. Suspend/resume paths can enable card-detect wake through `mmc_gpio_set_cd_wake()`.

## Dependencies
The header includes interrupt and type definitions and forward-declares `struct mmc_host`. Implementations depend on GPIO descriptor APIs and host slot state, but those are outside this header.

## Integration points
The helpers integrate with `struct mmc_host::slot` from `host.h`, host driver probe/remove paths, card-detect work scheduling, write-protect handling, and wakeup management.

## Risks
Active-high/active-low configuration mistakes invert card presence or write-protect state. Debounce and IRQ wake handling are platform-sensitive. Hosts with native detection must not conflict with GPIO detection paths.

## Test/build signals
Build host drivers that use GPIO slot helpers. Runtime coverage should include insertion/removal IRQs, polling fallback, write-protect reads, active-level overrides, debounce behavior, suspend wake from card-detect, and hosts without GPIO CD/RO lines.
