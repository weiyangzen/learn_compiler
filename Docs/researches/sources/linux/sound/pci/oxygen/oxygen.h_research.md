# Research: sources/linux/sound/pci/oxygen/oxygen.h

## Purpose
This is the central private interface for the Oxygen ALSA driver family. It defines PCM channel IDs, board feature flags, model callback contracts, per-device state, and common helper prototypes shared by all files in this directory.

## Important APIs/Data Structures
`struct oxygen_model` is the main model abstraction: board drivers supply callbacks for init, mixer setup, suspend/resume, PCM parameter programming, volume/mute updates, DAC routing, GPIO, UART, AC'97 switching, and register dumping. `struct oxygen` stores MMIO/PIO base, locks, ALSA objects, interrupt state, PCM state, DAC/SPDIF settings, work items, AC'97 shadows, UART buffers, saved registers, and an embedded `oxygen_model`.

## Control Flow
The header has no runtime control flow, but it defines how control flows across compilation units. The common PCI probe populates `struct oxygen`, a model resolver fills `chip->model`, and later core, PCM, mixer, interrupt, and PM code call the function pointers in that model.

## Dependencies
It includes Linux mutex/spinlock/waitqueue/workqueue APIs and `oxygen_regs.h`. It forward-declares ALSA and PCI structures to keep this header lightweight.

## Integration Points
Every listed Oxygen C file uses this header. It is the ABI between generic core code (`oxygen_lib.c`, `oxygen_pcm.c`, `oxygen_mixer.c`, `oxygen_io.c`) and board-specific code (`oxygen.c`, `se6x.c`, Xonar files).

## Risks
Because `struct oxygen_model` callbacks are optional and stateful, incorrect `device_config` or unset callbacks can produce missing PCMs, NULL calls, wrong DAC volume ranges, or unsafe hardware programming. Register shadow state also relies on all writes going through the helper APIs.

## Test/Build Signals
Build signals include all directory objects compiling against the same struct definitions. Runtime signals include successful ALSA device creation, working suspend/resume restore, and correct behavior across model-specific callback paths.
