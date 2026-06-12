# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/drx_driver.h

## Purpose

`drx_driver.h` is the broad vendor-style API contract for DRX demodulator drivers. It defines platform I2C hooks, tuner abstractions, DAP configuration defaults, capability flags, standards/channel enums, scan and channel data structures, configuration IDs, firmware/version/filter structures, access-protocol function tables, demodulator instance attributes, and string/helper macros.

## Important APIs/Data Structures

I2C integration starts with `struct i2c_device_addr` and BSP functions such as `drxbsp_i2c_init()`, `drxbsp_i2c_term()`, `drxbsp_i2c_write_read()`, and `drxbsp_i2c_error_text()`.

Tuner integration is modeled by `struct tuner_common`, `struct tuner_ops`, `struct tuner_instance`, and callback typedefs for open/close, set/get frequency, lock status, and I2C proxy access. Helper declarations provide default tuner frequency and I2C behavior.

Signal and channel modeling is covered by enums for standards, substandards, bandwidth, mirror, modulation, hierarchy, priority, code rate, guard interval, FFT mode, classification, interleave mode, carrier, frame, TPS, LDPC, pilot, code action, lock status, UI output, OOB standard, and many configuration identifiers. `struct drx_channel`, `struct drx_frequency_plan`, and `struct drx_scan_param` are the main channel/scan containers.

Firmware and control data include `struct drxu_code_info`, `struct drx_mc_version_rec`, `struct drx_filter_info`, version list structures, MPEG/audio/config structs, and register dump/access types. `struct drx_access_func` groups protocol operations for block and 8/16/32-bit register reads, writes, and read-modify-write operations.

`struct drx_common_attr` stores common demodulator state: microcode metadata, clocks, MPEG config, scan state, power mode, tuner parameters, current channel/standard, bootloader and capability flags. `struct drx_demod_instance` ties an I2C address, common attributes, device-specific attributes, and Linux `i2c_adapter` together.

## Control Flow

This header defines contracts rather than executing behavior. Implementations use the function pointers in tuner and access-protocol structs to dispatch hardware operations. Scan flow is represented by `drx_scan_func_t`, which receives init/next/stop commands and returns a candidate `struct drx_channel`. Configuration access macros route typed get/set calls through demod instance common attributes or device control functions.

## Dependencies

The header depends on Linux kernel base types, errno, and I2C definitions. It is included by DRX39xxJ public and access-protocol headers. It also defines DAP chunk-size defaults consumed by `drx_dap_fasi.h`.

## Integration Points

The DRX39xxJ state references `struct drx_demod_instance` from this file. Device-specific implementation code maps Linux DVB frontend operations to this generic DRX contract, uses BSP I2C functions for transport, and fills access function tables for the chosen DAP. Tuner code can plug into `struct tuner_instance` and `struct tuner_ops`.

## Risks

The file is large and encodes many hardware ABI values; enum or macro changes can corrupt control messages, channel interpretation, or register access. Several structures expose raw pointers to firmware, scan plans, strings, and device-specific attributes, so lifetime ownership must be clear in implementation code. The macro-heavy string and access helpers can hide type mismatches or side effects if arguments are not simple lvalues.

## Test/Build Signals

Build coverage should compile all DRX39xyJ implementation units that include this header and exercise both tuner and access-protocol typedef compatibility. Runtime signals include successful BSP I2C operations, correct tuner frequency programming, channel setup for supported standards, scan progression, firmware load/version handling, lock-status reporting, and valid access-protocol register reads/writes.
