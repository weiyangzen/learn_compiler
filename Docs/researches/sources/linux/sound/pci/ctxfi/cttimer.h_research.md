# Research: sources/linux/sound/pci/ctxfi/cttimer.h

## Purpose
This header declares the ctxfi PCM timer manager and timer instance API.

## Important APIs and Data Structures
It forward-declares `struct ct_timer`, `struct ct_timer_instance`, `struct ct_atc`, `struct ct_atc_pcm`, and `struct snd_pcm_substream`. It declares creation/free functions for timers and timer instances plus prepare/start/stop methods.

## Control Flow
The header has no implementation. The expected flow is: create a global timer with `ct_timer_new()`, create instances for PCM streams, prepare/start/stop each instance around PCM lifecycle events, free instances, then free the global timer.

## Dependencies
It depends on the surrounding ctxfi ATC and PCM abstractions, but uses forward declarations to keep compile dependencies light.

## Integration Points
`ctpcm.c` uses this API for per-stream period notification. `cttimer.c` implements the API and integrates with hardware IRQ callbacks.

## Risks
Callers must not free the global timer while instances remain active. Instance methods assume valid substream/runtime state.

## Test and Build Signals
Compilation validates the API signatures. Runtime PCM open/close/start/stop exercises instance lifecycle and backend timer selection.
