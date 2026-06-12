# Research: sources/linux/include/linux/mfd/si476x-core.h

## Purpose
This header defines the Silicon Labs SI476x radio MFD core object, power states, command APIs, frequency conversion helpers, and child-cell interface.

## Important APIs and Data Structures
The dominant symbol family is `SI476X_PROP` across 531 lines. Representative macros/constants: `SI476X_CORE_H`, `SI476X_DEFAULT_TIMEOUT`, `SI476X_TIMEOUT_TUNE`, `SI476X_TIMEOUT_POWER_UP`, `SI476X_STATUS_POLL_US`, `SI476X_WORK_TO_CORE`. Enums and enum-style groups: `si476x_freq_supported_chips`, `si476x_part_revisions`, `si476x_mfd_cells`, `si476x_power_state`, `si476x_tunemode`, `si476x_smoothmetrics`, `si476x_injside`, `si476x_i2c_type`, `si476x_power_grid_type`, `si476x_interrupt_flags`, and 7 more. Representative enum values: `SI476X_CHIP_SI4761`, `SI476X_CHIP_SI4764`, `SI476X_CHIP_SI4768`, `SI476X_REVISION_A10`, `SI476X_REVISION_A20`, `SI476X_REVISION_A30`, `SI476X_RADIO_CELL`, `SI476X_CODEC_CELL`, `SI476X_MFD_CELLS`, `SI476X_POWER_DOWN`, `SI476X_POWER_UP_FULL`, `SI476X_POWER_INCONSISTENT`, and 56 more. Defined structs: `si476x_core`, `si476x_func_info`, `si476x_power_down_args`, `si476x_rds_status_report`, `si476x_rsq_status_args`, `si476x_tune_freq_args`. Callable interfaces or inline helpers: `to_i2c_client`, `mutex_lock`, `mutex_unlock`, `si476x_core_stop`, `si476x_core_start`, `si476x_core_set_power_state`, `si476x_core_has_am`, `si476x_core_has_diversity`, `si476x_core_is_a_secondary_tuner`, `si476x_core_is_a_primary_tuner`, `si476x_core_is_in_am_receiver_mode`, `si476x_core_is_powered_up`, and 15 more.

## Control Flow
The SI476x core serializes command traffic through `cmd_lock`, tracks command completion through wait queues and atomics, and moves between power-down, full-power, and inconsistent states through exported start/stop/power-state helpers. Radio children convert V4L2 or Hz frequencies into chip units, issue command helpers, then consume report structures.

## Dependencies
Direct includes are `linux/kfifo.h`, `linux/atomic.h`, `linux/i2c.h`, `linux/regmap.h`, `linux/mutex.h`, `linux/mfd/core.h`, `linux/videodev2.h`, `linux/regulator/consumer.h`, `linux/mfd/si476x-platform.h`, `linux/mfd/si476x-reports.h`. It references kernel-facing types such as `i2c_client`, `regmap`, `mfd_cell`, `mutex`, `kfifo`, `work_struct`, `si476x_power_up_args`, `regulator_bulk_data`, and 8 more.

## Integration Points
Integration points include the SI476x I2C core, MFD radio/codec cells, V4L2 radio interfaces, RDS FIFO/report handling, GPIO reset, regulators, and board pinmux/power-up data.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Command serialization, power-state tracking, and report packing must match the chip firmware revision; otherwise radio operations can hang or decode stale data.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `to_i2c_client`, `mutex_lock`, `mutex_unlock`, `si476x_core_stop`, `si476x_core_start`, and 22 more; radio command tests validate power-up, tune/seek completion, and report decoding.
