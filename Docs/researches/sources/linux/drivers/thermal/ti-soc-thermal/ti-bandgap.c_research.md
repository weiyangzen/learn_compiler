# Research: sources/linux/drivers/thermal/ti-soc-thermal/ti-bandgap.c

## Purpose
This is the common TI bandgap temperature sensor platform driver. It handles register access, ADC conversion, interrupts, power/clock management, OF matching, sensor exposure, and suspend/resume for OMAP/DRA bandgap variants described by static `ti_bandgap_data`.

## Important APIs/Data Structures
External APIs include `ti_bandgap_read_update_interval()`, `ti_bandgap_write_update_interval()`, `ti_bandgap_read_temperature()`, `ti_bandgap_set_sensor_data()`, `ti_bandgap_get_sensor_data()`, and `ti_bandgap_get_trend()`. Key internal helpers are `ti_bandgap_read_temp()`, `ti_bandgap_force_single_read()`, `ti_bandgap_set_continuous_mode()`, IRQ handlers for TALERT/TSHUT, and `ti_bandgap_probe()`. Runtime state is `struct ti_bandgap`; static capabilities come from `struct ti_bandgap_data`.

## Control Flow
Probe builds state from OF match data, maps IO resources, requests TSHUT GPIO if needed, acquires clocks, validates efuse values, sets clock rate, powers hardware, programs counters and thresholds, sets continuous mode, registers cooling and thermal-zone interfaces per sensor, then enables TALERT IRQs. Temperature reads validate sensor id, optionally force one conversion, read/freeze hardware DTEMP, convert ADC to millidegrees, and return it. TALERT IRQ scans each sensor status, flips hot/cold masks to await the opposite edge, and calls the descriptor report callback. PM paths save/restore context and power/clock state.

## Dependencies
It depends on clocks, GPIO, IRQ, IO mapping, OF/platform infrastructure, CPU PM notifiers, reboot/poweroff, and descriptor files selected by Kconfig.

## Integration Points
OF compatibles select descriptors for OMAP3/4/5 and DRA752. Thermal glue functions from `ti-thermal-common.c` expose zones and CPU cooling through callbacks embedded in descriptors.

## Risks
`ti_bandgap_tshut_init()` logs `request_irq()` failure but returns `0`, which can mask an unavailable thermal shutdown interrupt. Feature flags drive register operations, so descriptor mistakes can cause bad MMIO writes. Errata 814 and freeze/history behavior require SoC-specific coverage.

## Test/Build Signals
Build with each SoC option. Runtime signals include successful probe, thermal zones per descriptor, working alert interrupts, TSHUT IRQ behavior, valid ADC conversion, update interval reads/writes, suspend/resume restore, and no PM notifier issues on excluded OMAP4430 systems.
