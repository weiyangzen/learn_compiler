# Research: sources/linux/sound/core/seq/seq.c

Purpose

This file is the ALSA sequencer core module entry point. It wires together the sequencer memory pool, queues, timers, system client, client manager device, proc info, and sequencer-device infrastructure.

Important APIs/Data Structures

- Module parameters expose `seq_client_load` and default timer class/sclass/card/device/subdevice/resolution.
- `alsa_seq_init` and `alsa_seq_exit` are the module init/exit functions.
- Module aliases expose the sequencer character device and `snd/seq` devname.

Control Flow

Initialization runs each sequencer subsystem init step in order, including client data, memory, queues, timers, system client, client-manager device, info entries, and sequencer-device support. On failure it unwinds already-initialized pieces. Exit shuts subsystems down in reverse order.

Dependencies

It depends on sequencer client manager, memory, queue, lock, timer, system, info, ALSA minors, and sequencer-device headers. Module parameter defaults depend on build-time timer configuration.

Integration Points

This is the root module for files like `seq_clientmgr.c`, `seq_fifo.c`, `seq_info.c`, and `seq_lock.c`. OSS sequencer and other sequencer clients depend on this core being present.

Risks

Init order is important because later subsystems assume earlier global state. Failure unwinding must match initialization to avoid leaked devices or dangling proc entries. Default timer parameters affect every sequencer queue unless overridden.

Test/Build Signals

Build and load `snd-seq` as built-in and module. Runtime signals include `/dev/snd/seq` registration, system client availability, proc info registration when enabled, and clean unload with dependent clients removed.
