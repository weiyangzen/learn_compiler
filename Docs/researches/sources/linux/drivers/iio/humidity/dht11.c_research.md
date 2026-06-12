# Research: sources/linux/drivers/iio/humidity/dht11.c

## Purpose
This platform IIO driver bit-bangs DHT11/DHT22-compatible humidity and temperature sensors through one GPIO line and an edge-triggered IRQ.

## Important APIs/Data Structures
- `struct dht11` stores GPIO/IRQ state, completion, lock, cached measurements, timestamp, and captured edge timings.
- Timing constants define start pulse length, bit thresholds, valid-cache duration, and timer-resolution warnings.
- `dht11_handle_irq()` records edges; `dht11_decode()` validates checksum and distinguishes DHT11 versus DHT22 formats.
- `dht11_read_raw()` performs the full request/capture/decode sequence.

## Control Flow
Direct reads reuse cached measurements for up to two seconds. On cache miss, the driver checks clock resolution, drives the GPIO low to start transmission, switches to input, requests both-edge IRQ capture, waits for completion, frees the IRQ, and tries possible offsets until decoding succeeds. Probe obtains the GPIO, maps it to an IRQ, initializes state, and registers two processed IIO channels.

## Dependencies
Uses GPIO descriptors, IRQs, completions, mutexes, timekeeping, delays, platform devices, OF matching, and IIO direct mode.

## Integration Points
Matches OF compatible `dht11`. The GPIO must support interrupts. The IIO channels expose processed milli-degree Celsius and milli-percent relative humidity values.

## Risks
Correctness is highly dependent on kernel timer resolution and IRQ latency. Ambiguous timing windows can produce checksum-dependent failures. Concurrent sysfs reads are serialized, but the temporary request/free IRQ path increases read latency and failure modes.

## Test/Build Signals
Build requires `CONFIG_DHT11` and `GPIOLIB` or `COMPILE_TEST`. Runtime logs report low timer resolution, too few edges, checksum failure, decode ambiguity, or missing GPIO IRQ.
