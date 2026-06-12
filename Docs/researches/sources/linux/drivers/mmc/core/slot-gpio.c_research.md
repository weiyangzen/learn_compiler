# Research: sources/linux/drivers/mmc/core/slot-gpio.c

## Purpose
`slot-gpio.c` provides generic GPIO helpers for MMC slot card-detect and read-only/write-protect signals. It lets host drivers request GPIO descriptors, read signal state, configure debounce and wake, and optionally use a card-detect IRQ.

## Important APIs/data structures
The private `struct mmc_gpio` stores card-detect/read-only descriptors, labels, debounce delay, ISR, and IRQ number. Exported APIs include `mmc_gpio_set_cd_irq()`, `mmc_gpio_get_ro()`, `mmc_gpio_get_cd()`, `mmc_gpiod_request_cd_irq()`, `mmc_gpio_set_cd_wake()`, `mmc_gpiod_request_cd()`, `mmc_gpiod_set_cd_config()`, `mmc_host_can_gpio_cd()`, `mmc_gpiod_request_ro()`, and `mmc_host_can_gpio_ro()`. The local header declares `mmc_gpio_alloc()`.

## Control flow
`mmc_gpio_alloc()` creates per-host slot GPIO context and default labels. `mmc_gpiod_request_cd()` obtains the card-detect GPIO, applies debounce/polarity overrides, and stores it. `mmc_gpiod_request_cd_irq()` either uses a supplied IRQ or converts the GPIO to an IRQ, requests a threaded interrupt, and falls back to polling on failure. The IRQ handler marks `host->trigger_card_event` and schedules delayed card detection. RO helpers mirror descriptor request and value read.

## Dependencies
The implementation depends on gpiod consumer APIs, devm allocation and IRQ request helpers, MMC host slot fields, jiffies, and interrupt wake controls.

## Integration points
Host controller drivers call these helpers while setting up an `mmc_host`. The MMC core later calls `host->ops->get_cd`/`get_ro` or uses `host->slot.cd_irq` and polling flags during detection and suspend wake.

## Risks
Polarity handling combines GPIO active-low flags, override requests, and MMC capability bits; wrong combinations invert card-detect or write-protect state. If IRQ request fails, the helper forces polling via `MMC_CAP_NEEDS_POLL`. `mmc_gpiod_set_cd_config()` assumes a card-detect GPIO has already been stored.

## Test/build signals
Build `slot-gpio.o`; probe hosts with CD/RO GPIOs; verify active-high/active-low behavior, debounce fallback, polling fallback when IRQ is unavailable, wake enable/disable during suspend, and correct card insertion/removal events.
