# Research: sources/linux/drivers/media/pci/cx25821/cx25821-gpio.c

## Purpose
Provides simple GPIO direction/value helpers and board GPIO initialization for cx25821 hardware.

## Important APIs/data structures
- `cx25821_set_gpiopin_direction()` is exported and updates low/high GPIO output-enable registers.
- `cx25821_set_gpiopin_logicvalue()` is a local helper that forces output direction and writes low/high GPIO data registers.
- `cx25821_gpio_init()` performs board-specific initial GPIO state.

## Control flow
Direction setting rejects pins `>= 47`, maps pins above 31 to high GPIO registers, reads the output-enable register, sets or clears the selected bit, and writes it back. Logic setting first switches the pin to output, then updates the data register bit. Initialization currently handles `CX25821_BOARD_CONEXANT_ATHENA10` and default the same way: set GPIO 5 high and wait 20 ms.

## Dependencies
Depends on `cx25821.h` for device/register macros and `Set_GPIO_Bit`/`Clear_GPIO_Bit`, plus `msleep` from kernel timing support.

## Integration points
`cx25821-core.c` calls `cx25821_gpio_init()` during hardware initialization. `cx25821-alsa.c` calls the exported direction helper to enable GPIO 0 for audio MCLK ADC output.

## Risks
The high-register bit calculation uses `pin_number - 31`, which makes pin 32 map to bit 1 rather than bit 0. Direction polarity is not self-documenting: a `pin_logic_value` of zero appears to configure output in the audio path. There is no locking around read-modify-write GPIO register updates.

## Test/build signals
Build requires GPIO register macros from local headers. Runtime signals are correct Medusa/Athena path selection via GPIO 5 and functional audio clocking when GPIO 0 is configured.
