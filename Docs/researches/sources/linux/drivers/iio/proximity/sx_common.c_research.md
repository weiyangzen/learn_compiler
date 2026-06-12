# Research: sources/linux/drivers/iio/proximity/sx_common.c

## Purpose
`sx_common.c` provides shared implementation for newer Semtech capacitive proximity/SAR IIO drivers. It centralizes IRQ handling, proximity reads, threshold events, triggered-buffer support, device initialization, and common probe mechanics while leaving chip-specific register details to callbacks.

## Important APIs/Data Structures
The exported APIs are `sx_common_read_proximity()`, `sx_common_read_event_config()`, `sx_common_write_event_config()`, `sx_common_probe()`, and the exported `sx_common_events[]` event specification. The code operates on `struct sx_common_data` and `struct sx_common_chip_info` from `sx_common.h`. Chip-specific hooks include `read_prox_data`, `check_whoami`, `init_compensation`, `wait_for_sample`, and `get_default_reg`.

## Control Flow
`sx_common_probe()` allocates an IIO device, initializes I2C regmap and regulators, checks identity, writes chip defaults, performs compensation, optionally registers an IRQ-backed trigger, sets up a triggered buffer, and registers the IIO device. Direct reads enable the target channel and conversion-done IRQ, wait for completion or a chip-specific sample delay, read a big-endian 16-bit sample, sign-extend it to the channel realbits, and disable temporary resources. The IRQ thread reads `SX_COMMON_REG_IRQ_SRC`; close/far bits cause event generation, while conversion-done completes direct reads. Buffer preenable/postdisable updates the enabled-channel bitmap.

## Dependencies
The file depends on I2C regmap, regulator bulk enable, mutex/completion primitives, IIO core, IIO events, triggers, and triggered buffers. Chip-specific drivers must provide the register layout and operations through `sx_common_chip_info`.

## Integration Points
This module exports symbols in the `SEMTECH_PROX` namespace for Semtech proximity drivers. It integrates with firmware defaults via chip `get_default_reg()` callbacks, with userspace via IIO raw/event/buffer interfaces, and with optional hardware IRQs for both events and trigger polling.

## Risks
Channel enable state combines raw-read and event bitmaps; incorrect chip masks or channel numbers can enable wrong hardware phases. The code assumes IRQ source bit ordering is common, shifted only by `irq_msk_offset`. Event generation uses cached proximity state and reports only changed enabled channels, so missed status reads can suppress expected event edges.

## Test/Build Signals
Build signals include successful namespace export linkage from chip drivers. Runtime checks should cover regulator acquisition, WHOAMI validation, default register programming, direct reads with and without IRQ, event enable/disable transitions, triggered-buffer capture, and IRQ-source clearing after interrupts.
