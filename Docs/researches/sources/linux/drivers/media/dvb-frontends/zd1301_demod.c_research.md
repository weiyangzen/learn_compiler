# Research: sources/linux/drivers/media/dvb-frontends/zd1301_demod.c

## Purpose
Implements the ZyDAS ZD1301 DVB-T demodulator as a platform driver. It exposes both a DVB frontend and an I2C adapter used to reach downstream tuner devices through demodulator register-mediated I2C transactions.

## Important APIs/Data Structures
- `struct zd1301_demod_dev` holds the platform device, frontend, emulated I2C adapter, and current gain.
- `zd1301_demod_platform_data` supplies `reg_read` and `reg_write` callbacks used by all hardware access.
- Exported `zd1301_demod_get_dvb_frontend()` and `zd1301_demod_get_i2c_adapter()` return objects created at probe.
- `zd1301_demod_ops` advertises SYS_DVBT capabilities and frontend callbacks.

## Control Flow
Probe validates platform data and parent driver, allocates state, writes initial sleep registers, registers the child I2C adapter, initializes frontend ops, and stores drvdata. Frontend init/sleep write fixed register sequences. Tuning requires tuner `.set_params` and `.get_if_frequency`, rejects IF values other than 36.15 MHz, validates 6/7/8 MHz bandwidth, and writes a demod setup sequence. Status reads register `0x6a24` and maps a narrow value range to full lock.

## Dependencies
Uses platform-device APIs, I2C adapter registration, DVB frontend APIs, jiffies/time polling, and callback-based register I/O from `zd1301_demod.h`.

## Integration Points
Parent USB or bridge code must instantiate the platform device with register callbacks. A tuner is expected to attach to the exported I2C adapter and provide frontend tuner operations. The module parameter `gain` dynamically affects register `0x6a43`.

## Risks
The I2C master implementation supports only limited transfer shapes and lengths. Transfer polling has a fixed 5 ms timeout. IF frequency is hard-coded to 36.15 MHz. Lock detection is based on an inferred register range, and comments note the gain algorithm is incomplete.

## Test/Build Signals
Build with `CONFIG_DVB_ZD1301_DEMOD`. Runtime should verify platform-data validation, I2C adapter registration, tuner access through supported transfer patterns, bandwidth rejection for unsupported values, lock-byte behavior, gain module parameter updates, and clean adapter removal.
