# Research: sources/linux/drivers/crypto/atmel-sha204a.c

## Purpose
Implements a Microchip/Atmel ATSHA204/A secure-element driver that exposes the chip’s random command through the kernel hwrng interface and publishes the OTP zone through sysfs. It reuses the shared Atmel I2C transport layer for both synchronous and asynchronous access.

## Important APIs/Data Structures
- `atmel_sha204a_rng_done()`: asynchronous random-command completion callback that stores the completed work item in `rng->priv` and releases the in-flight counter.
- `atmel_sha204a_rng_read_nonblocking()` and `atmel_sha204a_rng_read()`: hwrng entry points for async polling-style and synchronous reads.
- `atmel_sha204a_otp_read()` and `otp_show()`: OTP access helpers and sysfs attribute implementation.
- `atmel_sha204a_probe()` / `atmel_sha204a_remove()`: lifecycle hooks that bind the I2C helper, register the hwrng, and create/remove the sysfs group.
- Uses `struct atmel_i2c_client_priv` from the transport layer for serialized transport, active-use counting, and hwrng storage.

## Control Flow
Probe first delegates to `atmel_i2c_probe()` for bus validation and secure-element sanity checks, then initializes the embedded `hwrng`, registers it with low quality metadata, and creates the `atsha204a/otp` sysfs group. Blocking RNG reads build a random command on the stack, perform a synchronous `atmel_i2c_send_receive()`, and copy the returned bytes to the caller. Nonblocking reads limit concurrency to one outstanding async request per device using `tfm_count`; if a previous async read already finished, the buffered response in `rng->priv` is copied out immediately, otherwise a new `atmel_i2c_work_data` is allocated, initialized with a random command, and enqueued. The completion callback stores the finished work item back into `rng->priv` for the next poll. OTP sysfs reads iterate through each 4-byte word of the OTP zone with repeated synchronous read commands and hex-encode the collected bytes. Removal unregisters the RNG, flushes the shared I2C queue, removes the sysfs group, and frees any buffered async work item.

## Dependencies
- Shared I2C transport and command builders from `atmel-i2c.h` / `atmel-i2c.c`.
- Kernel hwrng, sysfs, I2C, workqueue, and scatterlist support.
- Device tree and I2C IDs for `atsha204` and `atsha204a`.

## Integration Points
- Registers as an I2C driver separate from the ECDH secure-element driver but using the same transport helper layer.
- Publishes a hardware RNG device to the hwrng framework and an `atsha204a/otp` sysfs group to userspace.
- Reuses the `tfm_count` field in `atmel_i2c_client_priv` as a single-flight counter for asynchronous RNG reads.

## Risks
- The code explicitly assigns RNG quality `1` because the device’s random output has low entropy; consumers must not assume a high-quality entropy source.
- `rng->priv` holds an allocated work item across calls, so lifecycle bugs around remove or failed async reads could leak or double-free memory.
- OTP sysfs reads perform a sequence of synchronous transactions; partial failure aborts the entire read and may be slow on constrained buses.

## Test/Build Signals
- Build signals include successful linkage against hwrng and sysfs APIs.
- Runtime signals include successful hwrng registration, readable `atsha204a/otp` sysfs output, and correct random-command completion in both blocking and nonblocking paths.
- Failure signals include I2C transaction warnings, invalid OTP address or readiness errors, and zero-byte nonblocking reads when an async request is already in flight.
