# Research: sources/linux/arch/powerpc/platforms/44x/warp.c

## Purpose
Board support for the PIKA Warp appliance. It does standard OF population, reports FPGA POST status, and optionally launches a board-specific digital thermal management path with LED takeover and emergency shutdown behavior.

## Important APIs/Data Structures
- `warp_post_info()`: reads FPGA POST status words.
- Conditional thermal path under `CONFIG_SENSORS_AD7414`:
  - `warp_gpio_led_pins[]` and `warp_gpio_leds`
  - `temp_isr()`: critical-temperature shutdown loop
  - `pika_setup_leds()`, `pika_setup_critical_temp()`
  - `pika_dtm_thread()`: periodic temperature/fan monitor
- `define_machine(warp)`: machine descriptor using UIC IRQs.

## Control Flow
- Standard device init probes OF buses.
- Late init either prints POST info only or, when AD7414 support is enabled, maps the FPGA, prints POST info, and starts `pika-dtm` as a kernel thread.
- The thread finds the AD7414 I2C client, configures thermal thresholds, requests its IRQ, periodically mirrors temperature into FPGA registers, checks fan rotation, and sleeps for one second.
- A critical temperature IRQ disables local interrupts, forces LED state changes, optionally pokes FPGA reset logic, and loops forever.

## Dependencies
- OF, GPIO consumer API, LEDs, I2C/SMBus, kthreads, IRQ core, and Warp-specific FPGA nodes.

## Integration Points
- Combines generic 44x machine hooks with strong board-specific thermal-management behavior.
- Uses a platform-created `leds-gpio` device so the board file retains direct LED control during emergency shutdown.

## Risks
- The critical-temperature path never returns and manually toggles LEDs forever.
- Multiple hard-coded FPGA offsets and board-specific DT compatibles make this fragile outside Warp hardware.
- The DTM thread assumes the AD7414 device is already instantiated by other board/DT logic.

## Test/Build Signals
- Build signal is board inclusion plus optional `CONFIG_SENSORS_AD7414`.
- Runtime signals include Warp POST log output, LED registration, thermal thread startup, fan warnings, and emergency shutdown behavior on thermal IRQs.
