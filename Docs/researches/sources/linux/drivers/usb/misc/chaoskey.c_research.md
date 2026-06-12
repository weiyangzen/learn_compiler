# Research: sources/linux/drivers/usb/misc/chaoskey.c

## Purpose
This file implements the USB driver for Altus Metrum ChaosKey and Araneus Alea hardware random-number generators. It exposes the raw entropy stream as a USB character device and registers the same device with the kernel `hwrng` subsystem.

## Important APIs/data structures
`struct chaoskey` is the main per-device object. It tracks the USB interface, bulk-in endpoint, URB and data buffer, open count, presence, read state, Alea first-read timeout state, wait queue, mutexes, and embedded `struct hwrng`.

Important entry points include `chaoskey_probe()`, `chaoskey_disconnect()`, `chaoskey_open()`, `chaoskey_release()`, `chaoskey_read()`, `chaoskey_rng_read()`, `_chaoskey_fill()`, and `chaos_read_callback()`. The file registers a `usb_class_driver` named `chaoskey%d` and a `usb_driver` named `chaoskey`.

## Control flow
Probe matches supported USB IDs, finds the first bulk-in endpoint, bounds the endpoint packet size to `CHAOSKEY_BUF_LEN`, allocates state, buffer, and URB, builds a stable hwrng name from product and serial when available, registers a character device minor, registers the hwrng callback, and enables autosuspend.

Reads share one buffer. `_chaoskey_fill()` wakes the interface with runtime PM, submits the bulk-in URB, waits for the completion callback, and returns bytes available or a timeout. `chaoskey_read()` copies buffered bytes to userspace, prioritizing the hwrng path through `rng_lock`. `chaoskey_rng_read()` locks the same device state, fills if empty, and returns available entropy to the hwrng core. Disconnect unregisters hwrng and char device state, poisons the URB, marks the device absent, and defers freeing while file descriptors remain open.

## Dependencies
The file depends on USB core, USB class-device registration, wait queues, mutexes, runtime PM, `hw_random`, slab allocation, and uaccess helpers. Device identity comes from the USB table for ChaosKey and Alea I.

## Integration points
The driver integrates with userspace through `/dev/chaoskey%d`, with kernel entropy consumers through `hwrng_register()`, and with USB runtime PM via autosuspend get/put calls around URB submission. The USB core invokes suspend/resume hooks; resume resets the Alea long first-read timeout behavior.

## Risks
The same entropy buffer serves char-device and hwrng consumers, so locking order and partial-copy accounting are critical. Timeout handling maps userspace read timeouts to `-EAGAIN`, while hwrng reads return zero bytes when no data is available. The Alea device needs a longer first timeout, and resume must reset that state after power loss. Disconnect/free lifetime depends on open counts and the global list lock.

## Test/build signals
Build signals include `MODULE_DEVICE_TABLE`, `module_usb_driver()`, hwrng support, and the USB class driver. Runtime signals include successful binding to supported IDs, creation of `/dev/chaoskey*`, hwrng registration, blocking and nonblocking reads, Alea first-read timing, autosuspend wakeups, and safe disconnect while reads or open file descriptors exist.
