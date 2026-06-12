# Research: sources/linux/sound/firewire/fireface/ff-proc.c

## Purpose

Creates Fireface ALSA proc diagnostics and provides shared clock-source labels for protocol status dumpers.

## Important APIs and Data Structures

`snd_ff_proc_get_clk_label()` maps `enum snd_ff_clock_src` to readable labels. `snd_ff_proc_init()` creates `/proc/asound/card*/firewire/status`, whose reader calls the selected protocol's `dump_status()` callback.

## Control Flow

Initialization creates the proc directory and status entry. A read delegates all model-specific register interpretation to the protocol object attached to `struct snd_ff_spec`.

## Dependencies

Depends on `ff.h`, ALSA info APIs, and protocol implementations in `ff-protocol-former.c` and `ff-protocol-latter.c`.

## Integration Points

This file is the common proc integration layer for all Fireface models, while preserving model-specific status layouts in the protocol modules.

## Risks

If a protocol does not provide a coherent `dump_status()` callback, proc output is empty or incomplete. Label array bounds are checked, so unknown source values suppress referred-clock labels.

## Test and Build Signals

Signals include proc entry creation and readable status output for former and latter Fireface protocols.
