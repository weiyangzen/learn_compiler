# Research: sources/linux/sound/pci/ctxfi/ctamixer.c

## Purpose

`ctamixer.c` implements X-Fi AMIXER and SUM resource managers. AMIXER resources route and scale audio from input resources into optional SUM nodes, while SUM resources collect mixer outputs for PCM and routing topologies.

## Important APIs and Data Structures

- `AMIXER_RESOURCE_NUM` and `SUM_RESOURCE_NUM` each expose 256 resource slots.
- `struct amixer` wraps a generic `struct rsc`, conjugate indexes, an input resource, an optional `struct sum`, and operation callbacks.
- `struct sum` wraps a generic resource and conjugate indexes.
- AMIXER operations include `set_input`, `set_scale`, `set_invalid_squash`, `set_sum`, `commit_write`, `commit_raw_write`, `setup`, and `get_scale`.
- `amixer_mgr_create()` and `sum_mgr_create()` initialize `rsc_mgr` instances and allocation locks.
- Allocation functions reserve one resource per master sample-rate conjugate and roll back on failure.

## Control Flow

AMIXER allocation reserves `desc->msr` indexes under `mgr_lock`, initializes the generic resource, assigns operation tables, and programs a muted/null setup. `amixer_setup()` sets input slot, scale, target sum, and commits all conjugates. Normal commit walks the AMIXER, input, and SUM conjugate resources in lockstep and calls the hardware table's `amixer_commit_write()` for each hardware slot. Raw commit writes only the current slot, used by interleaved recording paths.

SUM allocation follows the same resource-manager pattern without hardware register programming. Destroy paths return resource indexes, uninitialize resources, and free memory.

## Dependencies

The file depends on `ctamixer.h`, `cthardware.h`, generic resource helpers from `ctresource.h`, Linux allocation APIs, spinlocks, and the hardware method table supplied by `cthw20k1.c` or the 20K2 backend.

## Integration Points

`ctatc.c` creates AMIXER and SUM managers as part of ATC hardware-device setup. Playback and capture preparation allocate AMIXERs and SUMs to connect SRCs, DAIOs, and internal mixer outputs. Hardware-specific register format is isolated behind the `struct hw` AMIXER methods.

## Risks

Allocation loops use `desc->msr` as the number of conjugate resources; invalid or unexpectedly large MSR values can overrun fixed `idx[8]` arrays. Error rollback depends on the loop index state. AMIXER input and SUM resources must be reset to master before walking conjugates, or commit programming can target wrong slots. There is no explicit validation that `input->ops->output_slot` is non-null.

## Test and Build Signals

Build signals are successful linkage with `ctresource` and hardware backends. Runtime signals include successful manager creation, no `"Can't meet AMIXER resource request!"` or SUM errors during stream preparation, correct volume/mixer routing, clean resource release after PCM close, and no corrupted routes during multichannel playback/capture.
