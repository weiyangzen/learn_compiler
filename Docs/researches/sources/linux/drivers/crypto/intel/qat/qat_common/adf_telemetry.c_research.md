# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_telemetry.c

## Purpose
Implements the generic telemetry backend: capability validation, DMA buffer allocation, periodic snapshotting of firmware-written telemetry registers, and runtime start/stop control.

## Important APIs/Data Structures
Public entry points are `adf_tl_init`, `adf_tl_start`, `adf_tl_stop`, `adf_tl_shutdown`, `adf_tl_run`, and `adf_tl_halt`.

## Control Flow
Init validates the hardware telemetry description, allocates the telemetry object plus one coherent DMA buffer and a history ring of host copies, initializes locks/work, and marks all RP slots disabled. `adf_tl_start` checks firmware capability support. `adf_tl_run` sends the admin start command with the DMA address, validates returned slice counts, derives command-queue counts from slice multipliers, sets the requested history depth, and schedules delayed polling. The work handler watches the firmware message-count field, snapshots the DMA buffer when it changes, and rotates through history slots. Halt cancels work and sends the admin stop command. Shutdown frees all allocated telemetry memory.

## Dependencies
Uses admin telemetry commands, workqueue helpers from `adf_isr.c`, coherent DMA, telemetry hardware-data descriptors initialized by per-generation code, and firmware slice-count structures.

## Integration Points
Lifecycle is driven by `adf_init.c`, and the debugfs presentation layer in `adf_tl_debugfs.c` reads the history buffers populated here.

## Risks
This code bridges firmware DMA writes and host-side readers, so message-count synchronization and buffer-history locking are critical. If the firmware layout or message counter semantics change, snapshots may become torn or stale.

## Test/Build Signals
Successful admin start/stop commands, changing `msg_cnt`, and stable telemetry debugfs output are the main runtime signals.
