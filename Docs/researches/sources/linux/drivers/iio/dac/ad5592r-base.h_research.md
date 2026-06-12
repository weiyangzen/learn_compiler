# Research: sources/linux/drivers/iio/dac/ad5592r-base.h

## Purpose
This header defines the shared contract between the AD5592R/AD5593R bus wrappers and the common IIO/GPIO implementation. It contains register numbers, control bit definitions, the transport operation table, the shared per-device state, and exported probe/remove prototypes.

## Important APIs/Data Structures
`enum ad5592r_registers` names the chip's register addresses for DAC readback, ADC sequencing, GPIO setup, powerdown, tristate, reset, and related functions. `struct ad5592r_rw_ops` is the core abstraction layer for bus-specific DAC writes, ADC reads, register reads/writes, and GPIO readback. `struct ad5592r_state` stores device, regulator, GPIO chip, locks, scale table, DAC/control caches, pin modes/off-states, GPIO masks, and aligned SPI transfer buffers used by the SPI wrapper.

## Control Flow
The header itself has no executable flow. It establishes that bus drivers must populate `ad5592r_rw_ops` and call `ad5592r_probe()`, while the common core owns IIO registration, GPIO registration, and cleanup via `ad5592r_remove()`.

## Dependencies
It includes Linux types, cache alignment, mutex, GPIO chip, and IIO definitions. It forward-declares `struct device`, `struct regulator` usage is implicit in the state declaration through included kernel headers in consumers, and it is consumed by both SPI and I2C source files.

## Integration Points
The integration boundary is `ad5592r_probe(struct device *dev, const char *name, const struct ad5592r_rw_ops *ops)` plus `ad5592r_remove(struct device *dev)`. The register and bit macros are shared by the common core and transport wrappers to keep protocol encoding consistent.

## Risks
Because the state contains SPI-specific buffers even for I2C devices, changes to buffer layout must preserve alignment and not assume transport-specific ownership in common code. Any new transport operation must maintain the semantics expected by the core, especially readback channel tagging and GPIO readback format. Register enum changes can affect both wrappers and common channel setup.

## Test/Build Signals
Header changes should build both `ad5592r.c` and `ad5593r.c` with namespace imports intact. Useful signals are no structure layout compile errors, valid exported symbol use for `ad5592r_probe/remove`, and successful common-core registration through both SPI and I2C wrappers.
