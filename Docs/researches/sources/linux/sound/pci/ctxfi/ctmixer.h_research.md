# Research: sources/linux/sound/pci/ctxfi/ctmixer.h

## Purpose
This header defines the public mixer object and mixer port identifiers for ctxfi.

## Important APIs and Data Structures
`INIT_VOL` is the initial mixer volume. `enum MIXER_PORT_T` names wave, S/PDIF, PCM, mic, and line ports. `struct ct_mixer` stores the owning `ct_atc`, AMIXER/SUM resource arrays, switch state bitmap, routing callbacks, and optional PM resume callback. Public APIs are `ct_alsa_mix_create()`, `ct_mixer_create()`, and `ct_mixer_destroy()`.

## Control Flow
The header has no executable control flow. It defines the object contract used by creator/destructor code and by other ctxfi layers that request output resources or set mixer inputs.

## Dependencies
It includes `ctatc.h` and `ctresource.h`, so it depends on the ATC device abstraction and generic resource abstraction.

## Integration Points
`ctmixer.c` implements the declared functions. PCM/ATC routing code uses the `ct_mixer` callbacks to connect source resources to mixer ports.

## Risks
The struct exposes raw `void **` resource arrays, so type discipline depends on the implementation. Callers must not use callbacks until `ct_mixer_create()` has fully built topology.

## Test and Build Signals
Compilation of ctxfi mixer and ATC code validates this interface. Runtime signals include successful mixer creation and use of port routing callbacks by playback/capture setup.
