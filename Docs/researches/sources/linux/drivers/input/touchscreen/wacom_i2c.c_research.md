# Research: sources/linux/drivers/input/touchscreen/wacom_i2c.c

## Purpose
This file implements an I2C driver for Wacom Penabled EMR digitizers. It queries device capabilities, receives stylus reports on IRQ, and reports pen, eraser, stylus buttons, coordinates, and pressure through the input subsystem.

## Important APIs/Data Structures
- `struct wacom_features` stores queried maximum X/Y, maximum pressure, and firmware version.
- `struct wacom_i2c` stores the client, input device, raw report buffer, proximity state, and currently active tool.
- `wacom_query_device()` sends a feature-report request and parses the query response.
- `wacom_i2c_irq()` reads a report with `i2c_master_recv()` and reports tool/proximity/button/axis events.
- `wacom_i2c_open()` and `wacom_i2c_close()` gate IRQ delivery.

## Control Flow
Probe checks I2C functionality, queries features, allocates state and input device, configures supported keys and absolute axes using queried limits, requests a threaded IRQ, disables it until open, and registers the device. Each IRQ reads a report, identifies pen versus rubber before proximity is set, reports touch/stylus buttons, coordinates, and pressure, then syncs input.

## Dependencies
The driver depends on plain I2C transfers, threaded IRQs, unaligned little-endian access helpers, and input core. It matches the I2C id `WAC_I2C_EMR`.

## Integration Points
It registers an input device named `Wacom I2C Digitizer` with vendor id `0x56a`. The feature query is the integration contract that provides axis and pressure ranges used by the input device.

## Risks
Suspend and close both disable IRQs, while resume enables them unconditionally; platform PM ordering should avoid mismatched IRQ state. Report parsing assumes the Wacom query/report layout and does not validate the returned report length beyond the I2C receive status.

## Test/Build Signals
Build with I2C and Wacom I2C support. Runtime signals include successful feature query, IRQ enable on open, correct transitions between pen and eraser tools, and stable pressure/coordinate reports in `evtest`.
