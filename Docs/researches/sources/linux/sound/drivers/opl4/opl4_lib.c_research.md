# Research: sources/linux/sound/drivers/opl4/opl4_lib.c

## Purpose
`opl4_lib.c` is the low-level OPL4 device library. It performs register/memory access, detects the OPL4/OPL4-ML hardware, creates the companion OPL3 FM device, installs mixer/proc interfaces, and optionally creates the OPL4 sequencer device.

## Important APIs/data structures
- Exported accessors are `snd_opl4_write()`, `snd_opl4_read()`, `snd_opl4_read_memory()`, and `snd_opl4_write_memory()`.
- `snd_opl4_detect()` identifies hardware by memory configuration and mixer register behavior.
- `snd_opl4_create()` is the exported constructor returning optional OPL3 and OPL4 handles.
- `struct snd_opl4` owns FM/PCM port resources, locks, card pointer, proc/access mutex, and optional sequencer state.

## Control flow
Creation allocates `struct snd_opl4`, claims FM and PCM port regions, initializes locks, enables OPL4 mode through the OPL3 register block, validates device IDs/register writes, registers an ALSA codec device, creates the embedded OPL3 FM device, re-enables OPL4 after OPL3 setup, creates mixer and proc entries, and creates a sequencer device for non-ML hardware when sequencer support is enabled.

## Dependencies
The file depends on `opl4_local.h`, ALSA init/core/seq-device APIs, OPL3 library creation, Linux I/O port operations, resource management, and optional sequencer configuration.

## Integration points
Card drivers call `snd_opl4_create()` to get both OPL4 wavetable and OPL3 FM support. `opl4_mixer.c` and `opl4_proc.c` attach user-visible controls to the same card. `opl4_seq.c` binds to the created `SNDRV_SEQ_DEV_ID_OPL4` seq device.

## Risks
Busy waits have a small fixed timeout and do not report timeout status. Memory read/write functions rely on caller-provided offset/size and serialize only register access, not higher-level policy. OPL3 initialization temporarily disables OPL4, requiring the explicit re-enable step. Error unwinding crosses both OPL4 and OPL3 ALSA devices and must preserve ownership.

## Test/build signals
Build with `CONFIG_SND_OPL4_LIB` and OPL3 library dependencies. Runtime signals include successful port claims, OPL4 detection logs, mixer controls, optional proc entry, embedded OPL3 hwdep availability, and sequencer device creation for supported hardware.
