# Research: sources/linux/drivers/iio/chemical/sgp30.c

## Purpose
This driver supports Sensirion SGP30 and SGPC3 gas sensors over I2C. It exposes IAQ processed values and raw gas signals, runs the mandatory IAQ measurement cadence in a kernel thread, and validates feature-set compatibility.

## Important APIs/Data Structures
`struct sgp_data` stores the client, IAQ thread, mutex, feature-set fields, command selection, buffers, and IAQ buffer state. `struct sgp_device` maps product IDs to channel arrays. `union sgp_reading` and `struct sgp_crc_word` model CRC-protected words. Important routines include `sgp_read_cmd()`, `sgp_measure_iaq()`, `sgp_iaq_threadfn()`, `sgp_read_raw()`, and `sgp_check_compat()`.

## Control Flow
Probe reads the feature set, checks product/generation/version, configures IIO channels for the matched device, registers the device, and starts the IAQ thread. The thread issues IAQ init once, then repeatedly measures at the product interval and marks early default values as busy until the warm-up skip period expires. Direct raw reads either use the background IAQ buffer or issue measurement commands under lock.

## Dependencies
It depends on I2C, CRC8, kthreads, mutexes, delays, IIO core, and device-tree/I2C ID matching.

## Integration Points
The driver binds `sensirion,sgp30` and `sensirion,sgpc3`. Userspace sees VOC/CO2 processed channels and raw ethanol/H2 signals depending on product. The background thread is stopped in `.remove`.

## Risks
The thread return from `kthread_run()` is not checked for `ERR_PTR`, so probe can succeed with a failed thread pointer. IAQ reads return `-EBUSY` during warm-up/default values. Command timing and CRC validation are strict, and TODOs note missing baseline, humidity compensation, and SGPC3 power-mode support.

## Test/Build Signals
Build requires I2C and IIO. Runtime checks include feature-set compatibility logs/errors, IAQ channel reads after warm-up, raw signal reads, CRC error handling, and clean module removal that stops the IAQ thread.
