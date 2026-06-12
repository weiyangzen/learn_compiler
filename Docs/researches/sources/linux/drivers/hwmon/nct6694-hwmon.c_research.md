# Research: sources/linux/drivers/hwmon/nct6694-hwmon.c

## Purpose

`nct6694-hwmon.c` is a hwmon platform driver for the Nuvoton NCT6694 hardware monitor exposed through a USB-backed MFD device. It registers voltage, temperature, fan, and PWM channels with the hwmon core and translates standard hwmon reads and writes into NCT6694 command messages.

The driver handles 16 voltage inputs, 26 temperature inputs, 10 fan inputs, and 10 PWM outputs. Unlike the Super-I/O drivers in this group, it does not use port I/O or regmap. It communicates through packed command/report structures passed to `nct6694_read_msg()` and `nct6694_write_msg()`.

## Important APIs and Data Structures

`struct nct6694_hwmon_data` is the driver state. It stores a pointer to the parent `struct nct6694`, a mutex, cached hardware-monitor enable/frequency data in `struct nct6694_hwmon_control`, and reusable report/message buffers.

The important packed wire-format structures are:

- `struct nct6694_hwmon_control`, with enable bitmaps for VIN/TIN/FIN/PWM channels and PWM frequency bytes.
- `struct nct6694_hwmon_alarm`, with voltage high/low limits, temperature hysteresis/high limits, fan low limits, and SMI/alarm mode.
- `struct nct6694_pwm_control`, with manual PWM enable/value fields.
- `union nct6694_hwmon_rpt`, a reusable report view for voltage, temperature, fan, PWM, and status reads.
- `union nct6694_hwmon_msg`, a reusable control/alarm payload view.

The hwmon integration uses `nct6694_info`, `nct6694_hwmon_ops`, and `nct6694_chip_info`. Sensor-specific functions such as `nct6694_in_read()`, `nct6694_temp_write()`, and `nct6694_pwm_read()` implement the standard `.read`, `.write`, and `.is_visible` contract.

## Control Flow

Probe begins in `nct6694_hwmon_probe()`. It obtains the parent MFD state with `dev_get_drvdata(pdev->dev.parent)`, allocates state and reusable buffers, initializes the mutex, runs `nct6694_hwmon_init()`, then registers the hwmon device as `"nct6694"` with `devm_hwmon_device_register_with_info()`.

Initialization reads the hardware monitor control block to snapshot channel enable bits and PWM frequencies. It then reads the alarm block, sets `smi_ctrl` to `NCT6694_HWMON_REALTIME_IRQ`, and writes the alarm block back so alarms report in realtime mode.

Each sysfs read or write is routed through `nct6694_read()` or `nct6694_write()` by sensor type. The specific handlers build a `struct nct6694_cmd_header` with module, command, selector, offset, and length fields, then call the parent MFD message API. Report-channel reads use `NCT6694_RPT_MOD` with offsets such as `NCT6694_VIN_IDX(channel)` or `NCT6694_TIN_STS(channel / 8)`. Control and limit changes use `NCT6694_HWMON_MOD`; manual PWM writes use `NCT6694_PWM_MOD`.

All handlers take `data->lock` with `guard(mutex)` to serialize shared message buffer access and read-modify-write sequences.

## Dependencies

The file depends on the hwmon framework, platform driver infrastructure, and the NCT6694 MFD API from `<linux/mfd/nct6694.h>`. It also uses bitfield helpers, endian helpers for big-endian fan limit/report fields, and packed structures to match the USB command payload layout.

## Integration Points

The primary integration point is the parent NCT6694 MFD device. The hwmon child assumes the parent supplies `struct nct6694` and message transport functions. It exposes standard hwmon attributes for enable state, input readings, limits, alarms, PWM duty, and PWM frequency through the hwmon core.

Conversion helpers integrate NCT6694 units with hwmon units: voltages are 16 mV steps, temperatures are reported in millidegrees Celsius, fan values are RPM, and PWM frequencies are mapped between 100 to 25000 Hz and an 8-bit register.

## Risks

The driver reuses a single union report buffer and a single union control buffer. The mutex protects normal sysfs paths, but future asynchronous use would need the same locking discipline.

Several writes perform full-block read-modify-write operations. A stale block or transport failure after local mutation could leave `data->hwmon_en` or `data->msg` out of sync with hardware. Enable-state writes update the cached control block before sending it.

Temperature hysteresis write path reads the alarm block and then computes the hysteresis field from the current high limit. Any invalid or failed read must be handled carefully because the same packed structure is immediately reused for a write.

The report and control structures are tightly coupled to firmware command layout. Packing, endianness, and array bounds are critical.

## Test and Build Signals

The file declares a platform driver named `"nct6694-hwmon"` and `MODULE_ALIAS("platform:nct6694-hwmon")`, so build validation should include the NCT6694 MFD headers and parent interface. Compile signals should cover the packed payload structures, bitfield macros, and hwmon channel definitions.

Runtime validation should confirm that the platform child probes only with a parent `struct nct6694`, initialization sets realtime alarm mode, all channel classes appear with expected permissions, enable toggles update hardware, voltage and temperature scaling match raw reports, and PWM frequency clamps into the supported 100 to 25000 Hz range.
