# Research: sources/linux/drivers/spi/spi-mux.c

## Purpose

This file implements a generic SPI bus multiplexer. It binds as a SPI device on an upstream controller and registers a downstream SPI controller whose chip selects are implemented by a mux control, allowing more logical SPI chip selects than the parent hardware directly provides.

## Important APIs/Data Structures

`struct spi_mux_priv` stores the upstream `spi_device`, current mux-selected chip select, saved child message completion callback/context/device, and the `struct mux_control`. Important hooks are `spi_mux_setup()` and `spi_mux_transfer_one_message()` on the child controller, plus helper `spi_mux_select()` and completion wrapper `spi_mux_complete_cb()`.

## Control Flow

Probe allocates a SPI host under the parent SPI device, stores the controller on the parent with `spi_set_drvdata()`, raises lockdep subclasses because downstream controller locks nest under the parent bus lock, obtains the mux control, copies capability fields from the parent controller, sets the downstream chip-select count to `mux_control_states()`, and registers the child controller.

For each downstream message, `spi_mux_transfer_one_message()` selects the requested mux state, saves the original message completion fields and child `spi_device`, substitutes a wrapper completion and the upstream `spi_device`, and submits the same message asynchronously to the parent with `spi_async()`. When the parent completes, `spi_mux_complete_cb()` restores the child message fields, finalizes the downstream message, and deselects the mux.

`spi_mux_select()` also mirrors child speed, mode, and bits-per-word onto the upstream SPI device and calls `spi_setup()` when the selected child CS changes. `spi_mux_setup()` proactively calls `spi_setup()` on the parent, but the real per-child setup is deferred until transfer time because the active downstream device is not otherwise known.

## Dependencies

The driver depends on the SPI core, mux consumer framework, module SPI driver registration, lockdep, and allocation helpers. It does not directly touch hardware registers; hardware selection is delegated to the mux provider and data transfer to the parent SPI controller.

## Integration Points

It matches SPI device ID `spi-mux` and OF compatible `spi-mux`. It integrates as a bridge between one parent SPI device and a registered child controller. The child controller inherits parent `mode_bits`, `flags`, and `bits_per_word_mask`, uses asynchronous messages, and defers message optimization because the message is forwarded with temporary field substitution.

## Risks

The driver mutates `spi_message` fields while forwarding to the parent, so callback restoration must always run on parent completion. Errors returned before `spi_async()` leave the message untouched, but failures after submission depend on parent completion semantics. Only one current message is assumed via `ctlr->cur_msg` in the completion callback. Parent setup is changed based on each downstream device, so concurrent or poorly serialized uses would be unsafe without SPI core locking. Mux deselection happens only after completion, so parent drivers must reliably call the completion path.

## Test/Build Signals

Build requires SPI and mux consumer support. Runtime signals include successful `devm_mux_control_get()`, downstream controller registration with the expected number of mux states, correct child-device enumeration under the mux controller, parent transfers completing through `spi_mux_complete_cb()`, and no lockdep complaints from nested SPI controller locking.
