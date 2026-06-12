# Research: sources/linux/drivers/media/usb/dvb-usb-v2/rtl28xxu.c

## Purpose
This file implements the DVB USB v2 bridge driver for Realtek RTL2831U/RTL2832U/RTL2832P devices. It handles vendor USB control transfers, I2C bridging, chip detection, tuner and demod probing/attachment, power and frontend control, remote control, PID filtering, SDR platform registration, and USB ID binding.

## Important APIs/Data Structures
`struct rtl28xxu_dev` from the header stores transfer buffer, chip/tuner IDs, demod page cache, I2C clients, slave demod selection, SDR platform device, and platform data unions. Important functions are `rtl28xxu_ctrl_msg()`, register helpers, `rtl28xxu_i2c_xfer()`, chip-specific `read_config`, `frontend_attach`, `tuner_attach`, power control, RC query/config, and PID filter callbacks. `rtl28xxu_props` binds these into DVB USB v2.

## Control Flow
Identify probes chip type using an I2C direct-access command unsupported by RTL2831U. `read_config` powers/probes GPIOs and detects tuner IDs, then optional slave demods. Frontend attach registers RTL2830 or RTL2832 demod I2C clients and optional MN88472/MN88473/CXD2837ER/Si2168 slave demods. Tuner attach binds direct `dvb_attach()` tuners or I2C client tuners, and may register `rtl2832_sdr`. Power control toggles GPIOs, demod resets/PLL, endpoint stall/reset, and USB halt clearing.

## Dependencies
The file depends on DVB USB v2, Linux USB/I2C/platform APIs, RC core when enabled, RTL2830/RTL2832 demod drivers, optional slave demods, many tuner drivers, and `rtl2832_sdr`.

## Integration Points
It integrates with demod drivers through I2C client platform data, with tuners through demod muxed I2C adapters, with RC core using NEC or raw IR, with SDR through platform device registration, and with DVB USB stream/PID callbacks.

## Risks
The I2C adapter supports three access methods with strict message-size limits and special demod page caching. Slave demod attach failure intentionally degrades to master-demod-only mode. Some tuner callbacks recover parent state through I2C adapter ancestry, which is fragile. RC can be disabled to avoid SDR sample loss.

## Test/Build Signals
Build requires compatible selected tuner/demod configs. Runtime signals include chip ID detection, tuner/slave-demod probe logs, successful DVB-T/T2/C attach where hardware supports it, PID filter behavior, RC input, SDR registration for supported tuners, and stable streaming from endpoint `0x81`.
