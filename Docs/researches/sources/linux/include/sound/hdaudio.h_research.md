# Research: sources/linux/include/sound/hdaudio.h

## Purpose
This is the generic HDA core header. It defines the base HDA device, driver, bus, response rings, stream descriptors, register access helpers, stream lifecycle APIs, DSP stream helpers, widget helpers, and a small dynamic array utility shared by legacy and extended HDA drivers.

## Important APIs/Data Structures
Important types include `hda_nid_t`, `struct snd_array`, `struct hdac_device`, `struct hdac_driver`, `struct hdac_bus_ops`, `struct hdac_ext_bus_ops`, `struct hdac_rb`, `struct hdac_bus`, and `struct hdac_stream`. Key APIs cover device init/register/unregister, verb read/write, parameter reads, connection discovery, stream format construction, power management, bus init/exit, command IO, chip reset, IRQ handling, stream page allocation, stream assignment/setup/start/stop/reset/sync, DSP prepare/trigger/cleanup, and array allocation.

## Control Flow
Controller drivers initialize `hdac_bus`, reset and start command IO, discover codecs as `hdac_device` objects, bind `hdac_driver` instances, and execute verbs through bus callbacks. PCM code assigns an `hdac_stream`, configures buffer descriptors and format, starts/stops the stream, and releases it. Power helpers wrap runtime-PM state, while register macros route MMIO through aligned or normal access as required.

## Dependencies
The header includes Linux device, interrupt, IO, PCI, runtime PM, timecounter, and polling headers plus ALSA core, PCM, memalloc, HDA verbs, and HDA register definitions. DSP helpers are gated by `CONFIG_SND_HDA_DSP_LOADER`.

## Integration Points
This file is the base contract beneath `hda_codec.h`, `hda_component.h`, `hda_regmap.h`, and `hdaudio_ext.h`. It connects ALSA PCM streams, DMA buffers, controller MMIO, codec devices, bus drivers, and power management.

## Risks
Concurrency is central: command rings, unsolicited queues, stream locks, runtime PM, and IRQ handling all share bus state. Register helper misuse can break controllers requiring aligned MMIO. Stream ownership fields such as `opened`, `running`, `locked`, `assigned_key`, and `direction` must remain consistent.

## Test/Build Signals
Build signals include HDA core, controller, codec, and DSP-loader configurations. Runtime signals include codec enumeration, verb response correctness, stream start/stop without underruns, IRQ handling, suspend/resume stability, and successful DSP firmware stream operations when enabled.
