# Research: sources/linux/drivers/mmc/core/pwrseq_emmc.c

## Purpose
`pwrseq_emmc.c` provides a platform driver for simple eMMC hardware reset sequencing using a reset GPIO. It also registers a high-priority restart notifier for non-sleeping GPIOs so emergency reboot can reset eMMC before system restart handlers run.

## Important APIs and Data Structures
- `struct mmc_pwrseq_emmc` embeds `struct mmc_pwrseq`, a `struct notifier_block`, and a `struct gpio_desc *reset_gpio`.
- `mmc_pwrseq_emmc_ops` implements the `.reset` callback.
- `mmc_pwrseq_emmc_of_match[]` matches `compatible = "mmc-pwrseq-emmc"`.
- The module registers `struct platform_driver mmc_pwrseq_emmc_driver`.

## Control Flow
- Probe allocates provider state, requests the `reset` GPIO as initially low, optionally registers a restart handler for non-sleeping GPIOs, initializes the generic `mmc_pwrseq` fields, stores driver data, and registers with `mmc_pwrseq_register()`.
- `mmc_pwrseq_emmc_reset()` pulses reset high for 1 microsecond, low, then waits 200 microseconds.
- The restart notifier performs the same pulse with non-sleeping `gpiod_set_value()` and priority 255.
- Remove unregisters the restart handler and the power-sequence provider.

## Dependencies
- Depends on platform device, GPIO consumer, reboot notifier, delays, module, and `pwrseq.h`.
- Requires device tree matching and a `reset-gpios`/reset GPIO provider compatible with `devm_gpiod_get(dev, "reset", ...)`.

## Integration Points
- Registered providers are discovered by `pwrseq.c` through the host's `mmc-pwrseq` phandle.
- `mmc.c` can trigger the reset callback from fallback reset recovery.
- Restart notifier integrates outside the normal MMC host path during emergency reboot.

## Risks
- Sleepy GPIOs cannot be used in the emergency reboot notifier; the driver logs a notice and disables that path.
- Remove unconditionally unregisters `reset_nb`; correctness depends on restart-handler APIs tolerating an unregistered notifier or on registration having occurred only for non-sleeping GPIOs.
- Reset pulse timings are hardware assumptions; changing them can break boards relying on these exact delays.

## Test and Build Signals
- Build requires GPIO consumer and restart notifier support.
- Runtime signals include successful platform probe for `mmc-pwrseq-emmc`, provider allocation by a host, and visible reset pulses during MMC reset recovery or emergency restart.
- Error signals are GPIO acquisition failures and the notice about sleepy GPIO emergency reset being disabled.
