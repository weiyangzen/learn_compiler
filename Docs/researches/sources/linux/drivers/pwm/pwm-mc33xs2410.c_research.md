# Research: sources/linux/drivers/pwm/pwm-mc33xs2410.c

## Purpose
SPI driver for the NXP MC33XS2410 high-side switch with four PWM outputs, plus exported register helpers for companion functions such as hwmon.

## Important APIs/Data Structures
- SPI frame helpers read/write 16-bit command/response frames with up to five transfers.
- Exported APIs: `mc33xs2410_read_reg_ctrl()`, `mc33xs2410_read_reg_diag()`, and `mc33xs2410_modify_reg()` in namespace `PWM_MC33XS2410`.
- PWM ops are `.apply` and `.get_state`.
- Register macros encode global mode, polarity, enable, frequency, duty, watchdog, and frame fields.

## Control Flow
Probe allocates four PWM channels, configures SPI as 16-bit with `SPI_CS_WORD`, deasserts optional reset GPIO, disables the watchdog, switches the device to normal mode, registers the PWM chip, then creates an auxiliary `hwmon` device. Apply clamps period to supported range, reads polarity/enable control registers, computes frequency step/count and 8-bit relative duty, handles impossible 0% cases by disabling or forcing constant-high behavior, writes frequency/duty/polarity/enable in one multi-register SPI sequence. get_state reads frequency, duty, polarity, and enable registers and reconstructs the PWM state.

## Dependencies
Depends on SPI, optional reset GPIO, auxiliary bus, exported MC33XS2410 header, PWM core, and integer bitfield helpers.

## Integration Points
OF compatible and SPI ID are `nxp,mc33xs2410`/`mc33xs2410`. The auxiliary hwmon device and exported register helpers let other drivers share the same SPI device access model.

## Risks
The hardware cannot generate true 0% duty, so the driver emulates with disable or polarity tricks. Configuration is not atomic and output can be between old and new settings. Period range is limited to 0.5 Hz to 2048 Hz-derived steps. SPI transfer framing and chip-select-per-word requirements are critical.

## Test/Build Signals
Build with SPI, GPIO, auxiliary bus, PWM, and namespace export support. Runtime tests should cover period bounds, 0% normal/inverted behavior, get_state roundtrip, watchdog disable failure, reset GPIO handling, and auxiliary hwmon creation.
