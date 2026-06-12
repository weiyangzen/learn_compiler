# Research: sources/linux/include/linux/dm-region-hash.h

## Purpose
This header declares the device-mapper region hash helper, which tracks region state and recovery for mirror-like targets using a dirty log.

## Important APIs/Data Structures
`enum dm_rh_region_states` defines clean, dirty, nosync, recovering, and delayed states. `struct dm_region_hash` and `struct dm_region` are opaque. APIs create/destroy the hash, query the dirty log, get per-region context, read/set/update states, flush, increment/decrement pending bios, delay bios, mark nosync, and drive recovery start/end.

## Control Flow
A target creates a region hash around a dirty log and callbacks. Incoming bios increment pending region state, may be delayed or marked nosync, and decrement when complete. Recovery is prepared, started per region, ended with success or error, and controlled by start/stop calls.

## Dependencies
It depends on `dm-dirty-log.h`, bios, bio lists, mempools, and device-mapper target logic.

## Integration Points
The helper sits between DM mirror target I/O submission, dirty-log persistence, and recovery workers. Callback hooks let targets wake workers and dispatch delayed bios.

## Risks
Incorrect pending counts can release a region while I/O is still active. Recovery state must be synchronized with dirty-log updates or mirrors can be considered clean too early.

## Test/Build Signals
Signals include mirror target builds, delayed bio replay, region state transitions under errors, recovery in-flight accounting, and flush behavior before table suspend.
