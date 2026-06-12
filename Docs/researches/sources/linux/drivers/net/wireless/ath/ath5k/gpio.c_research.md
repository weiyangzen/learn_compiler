# Research: sources/linux/drivers/net/wireless/ath/ath5k/gpio.c

## Purpose

`gpio.c` provides low-level GPIO and hardware LED register control for ath5k devices. It configures GPIO pins as input or output, reads and writes GPIO pin state, sets GPIO interrupt routing for RFKill, and controls built-in LED_0/LED_1 hardware blink modes through PCI configuration bits.

## Important APIs/Data Structures

- `ath5k_hw_set_ledstate()` maps `AR5K_LED_*` states to hardware LED mode bits in `AR5K_PCICFG`, with separate handling for AR5210.
- `ath5k_hw_set_gpio_input()` and `ath5k_hw_set_gpio_output()` configure a GPIO direction using `AR5K_GPIOCR`.
- `ath5k_hw_get_gpio()` reads one GPIO from `AR5K_GPIODI`; invalid pins return `0xffffffff`.
- `ath5k_hw_set_gpio()` writes one GPIO output bit through `AR5K_GPIODO`.
- `ath5k_hw_set_gpio_intr()` configures edge/level selection for a GPIO interrupt and enables `AR5K_IMR_GPIO` in `ah->ah_imr` and `AR5K_PIMR`.
- Data state is held in `struct ath5k_hw`; key fields are `ah_version` and `ah_imr`.

## Control Flow

The LED path first clears existing LED mode bits, selects a state-specific mode (`SCAN`, `AUTH`, `INIT`, `ASSOC`, `RUN`, or default), and writes the chip-appropriate bit pattern. AR5210 has its own LED control encoding, so the function computes both normal and legacy values before writing.

GPIO direction setters validate `gpio < AR5K_NUM_GPIO`, then update the relevant direction bits in `AR5K_GPIOCR`. The getter masks and shifts `AR5K_GPIODI`, while the setter read-modify-writes `AR5K_GPIODO`.

GPIO interrupt setup validates the pin, clears prior selection/output bits, selects the target GPIO, enables interrupt generation, chooses polarity/level through `AR5K_GPIOCR_INT_SELH`, records GPIO interrupt enablement in the software interrupt mask, and writes the hardware primary interrupt mask bit.

## Dependencies

- Includes `ath5k.h`, `reg.h`, and `debug.h`.
- Depends on register helper macros/functions: `ath5k_hw_reg_read()`, `ath5k_hw_reg_write()`, `AR5K_REG_ENABLE_BITS()`, and `AR5K_REG_DISABLE_BITS()`.
- Uses GPIO and LED register macros from `reg.h`, including `AR5K_GPIOCR_*`, `AR5K_GPIODI`, `AR5K_GPIODO`, `AR5K_PCICFG_*`, `AR5K_NUM_GPIO`, and `AR5K_IMR_GPIO`.

## Integration Points

- `led.c` uses the GPIO output APIs for software-controlled vendor LEDs.
- `rfkill.c` uses GPIO direction, value, and interrupt APIs for EEPROM-described RFKill switches.
- Attach and mac80211 state-change paths call `ath5k_hw_set_ledstate()` for built-in hardware LED status.
- The interrupt masking path in `dma.c` owns the broader interrupt mask state that `ath5k_hw_set_gpio_intr()` updates.

## Risks

- Invalid GPIO handling differs by API: setters return `-EINVAL`, getter returns `0xffffffff`, and interrupt setup silently returns.
- `ath5k_hw_set_gpio_intr()` directly enables `AR5K_PIMR` instead of going through the full `ath5k_hw_set_imr()` path, so mask synchronization must remain consistent.
- LED semantics vary across AR5210 and later chips; wrong bit mapping can leave LEDs inverted or stuck.
- GPIO registers are shared between RFKill and LEDs, so pin ownership must be coordinated by callers.

## Test/Build Signals

- Build coverage should confirm all GPIO/LED macros exist for supported chip variants.
- Runtime validation should check LED transitions during init, scan, association, and shutdown on both hardware LED and GPIO LED devices.
- RFKill testing should verify interrupt polarity from EEPROM and actual switch state.
- Regression checks should include invalid GPIO pin handling and suspend/resume cases where LED/GPIO state may be restored by higher layers.
