# Research: sources/linux/drivers/tty/hvc/hvc_dcc.c

## Purpose
This file implements an HVC backend for ARM DCC debug communication. It supports early console output and normal HVC tty operation using DCC status, input, and output primitives.

## Important APIs/data structures
The backend exposes `hvc_dcc_get_put_ops` with `hvc_dcc0_get_chars()` and `hvc_dcc0_put_chars()`. It uses `DCC_STATUS_RX`, `DCC_STATUS_TX`, two KFIFOs (`inbuf`, `outbuf`), `dcc_lock`, and work items `dcc_pwork`/`dcc_gwork` for SMP serialization when `CONFIG_HVC_DCC_SERIALIZE_SMP` is enabled.

## Control flow
Early boot registration uses `EARLYCON_DECLARE(dcc, ...)`; `dcc_early_console_setup()` waits for transmit availability and installs `dcc_early_write()`. Console init checks DCC availability and calls `hvc_instantiate(0, 0, ...)`. Device init checks again, warns if SMP serialization is enabled, optionally disables CPU hotplug, and calls `hvc_alloc()`. Normal I/O either directly reads/writes DCC or funnels access through CPU0-backed FIFOs and workqueues.

## Dependencies
It depends on `asm/dcc.h`, CPU/SMP APIs, `kfifo`, `serial_core` earlycon helpers, and the HVC core API.

## Integration points
The file integrates with `hvc_console.c` via `hv_ops`, early console via `EARLYCON_DECLARE`, and console initialization via `console_initcall`.

## Risks
Busy-waiting on DCC status can stall if firmware/debug transport is unavailable. The SMP serialization mode is explicitly debug-oriented, disables CPU hotplug, and depends on CPU0 availability. FIFO backpressure can truncate accepted writes to FIFO capacity.

## Test/build signals
Build coverage depends on ARM DCC support and related config options. Runtime signals include earlycon `dcc` output, successful `hvc0` registration, DCC availability probing, and, for serialized SMP, warning output plus scheduled CPU0 work handling queued bytes.
