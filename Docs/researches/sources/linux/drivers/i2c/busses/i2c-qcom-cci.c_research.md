# Research: sources/linux/drivers/i2c/busses/i2c-qcom-cci.c

## Purpose

This file implements the Qualcomm Camera Control Interface as one or two I2C adapters. CCI is queue-based hardware commonly used for camera sensors; the driver programs queue commands for short reads and writes, handles CCI interrupts, and exposes normal I2C/SMBus-emulated functionality with controller-specific message length quirks.

## Important APIs and Data Structures

`struct hw_params` contains SCL/SDA timing fields for standard, fast, and fast-plus modes. `struct cci_data` describes a SoC variant: number of masters, adapter quirks, queue sizes, and timing tables. `struct cci_master` embeds one `i2c_adapter`, master index, speed mode, status, completion, and parent pointer. `struct cci` owns shared MMIO, IRQ, clocks, match data, and up to two masters.

The local I2C algorithm is `cci_algo`, with `.xfer = cci_xfer` and functionality `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.

## Control Flow

Probe reads child OF nodes under the CCI controller. Each available child with a valid `reg` index becomes one `cci_master` adapter, inherits the child OF node, and picks timing mode from `clock-frequency`. Probe maps MMIO, obtains all clocks, enables them, requests the IRQ, resets the controller, initializes timing and interrupt masks, enables runtime PM, and registers each configured adapter.

Transfers take a runtime PM reference, then process each message independently. Writes validate and drain queue 0, enqueue `SET_PARAM`, packed `WRITE` payload words, and an interrupting `REPORT`, then start the queue. Reads validate queue 1, enqueue `SET_PARAM` and `READ`, start the queue, and pull words from the read buffer while skipping the first byte in the first word. `cci_run_queue()` waits on the master completion and returns the per-master status set by the ISR.

The ISR clears global IRQ state, completes reset/read/report events, handles halt acknowledgements by issuing per-master resets, maps NACK errors to `-ENXIO`, other errors to `-EIO`, and requests a queue halt on error.

## Dependencies

The driver depends on platform devices, OF child nodes, clocks, MMIO, interrupts, completions, runtime PM, and the I2C core. It uses match-data timing tables for several Qualcomm CCI generations.

## Integration Points

OF match data selects `cci_v1_data`, `cci_v1_5_data`, `cci_v2_data`, or `cci_msm8953_data` for compatible strings such as `qcom,msm8916-cci`, `qcom,msm8996-cci`, and related entries. Child nodes identify each I2C master by `reg` and optional `clock-frequency`. Adapter quirks limit read/write lengths according to queue capacity.

## Risks

Queue capacities are small, so overly long messages depend on I2C core quirk enforcement. Read buffer accounting expects a specific hardware word format with a skipped leading byte. Error handling halts and resets queue groups; missed halt/reset completions can lead to timeouts. Probe must clean up OF node references and partially registered adapters correctly on failure.

## Test and Build Signals

Build should cover platform, OF, clock bulk, runtime PM, and I2C adapter quirks. Runtime tests should validate one-master and two-master variants, standard/fast/fast-plus timing selection, short sensor register reads/writes, NACK-to-`-ENXIO` behavior, queue timeout reset/reinit, runtime suspend/resume clock gating, and removal halting all masters.
