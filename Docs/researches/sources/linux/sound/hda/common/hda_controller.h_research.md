# Research: sources/linux/sound/hda/common/hda_controller.h

## Purpose
`hda_controller.h` defines the shared controller abstraction for ALSA HD-audio controller drivers. It provides capability flags, central controller/stream/PCM structures, register access wrappers, and exported controller operations implemented in `controller.c`.

## Important APIs/data structures
- Driver capability flags (`AZX_DCAPS_*`) describe MSI support, snooping, i915 binding, position fixes, stream tag policy, runtime PM, PIO commands, alignment quirks, and hardware workarounds.
- `struct azx_dev` wraps `struct hdac_stream` and adds IRQ/preamble state such as `irq_pending` and `insufficient`.
- `struct hda_controller_ops` lets bus-specific code disable MSI/reset IRQ, validate stream positions, and control link power.
- `struct azx_pcm` binds an ALSA PCM object to a codec and `struct hda_pcm`.
- `struct azx` embeds `struct hda_bus` and stores card/PCI pointers, stream counts and offsets, caps, callback arrays, locks, PCM list, codec probe options, and runtime flags.
- Register macros (`azx_readl()`, `azx_writel()`, etc.) wrap `snd_hdac_chip_*` operations.
- Public functions cover PCM position, stream stop, stream page allocation/free, chip init/stop/reset, interrupt handling, bus init, codec probe/configure, and stream init/free.

## Control flow
Controller drivers populate `struct azx`, set capability flags and callbacks, call `azx_bus_init()`, initialize hardware with `azx_init_chip()`, call `azx_init_streams()`, probe codecs with `azx_probe_codecs()`, configure codecs with `azx_codec_configure()`, and then expose PCMs through codec build paths. Runtime PCM operations use `get_azx_dev()` to recover the assigned stream from `runtime->private_data`.

## Dependencies
The header depends on Linux timecounter/interrupt support, ALSA core/PCM/init headers, and HDA codec/register definitions. It assumes the lower-level `hdac_bus` and `hdac_stream` infrastructure from the sound HDA core.

## Integration points
- `controller.c` implements the declared functions and uses all core structures.
- PCI or platform HDA drivers populate the `azx` object and controller ops.
- Codec-side code reaches the controller through the embedded `hda_bus` and exported PCM attachment path.
- Optional i915 component integration is encoded in `AZX_DCAPS_I915_COMPONENT`.

## Risks
- Capability flags are bit-packed and hardware-specific; setting a wrong flag can alter command transport, stream tags, DMA alignment, or PM behavior.
- Stream index offsets and counts must match hardware register layout or `stream_direction()` and IRQ routing will be wrong.
- `azx_snoop()` returns true on non-x86 regardless of `chip->snoop`, so portability assumptions differ by architecture.
- `get_azx_dev()` trusts PCM runtime private data to be initialized by open.

## Test/build signals
- Build signals include successful inclusion by controller implementations and no flag conflicts.
- Runtime signals include correct stream enumeration, codec probing, PCM open/close, IRQ handling, and behavior under each enabled controller capability quirk.
