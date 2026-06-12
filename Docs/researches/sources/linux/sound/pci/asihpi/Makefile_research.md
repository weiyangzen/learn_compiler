# Research: sources/linux/sound/pci/asihpi/Makefile

## Purpose

This Makefile defines how the AudioScience ASIHPI ALSA PCI driver is built inside the Linux kernel sound tree. It groups the ALSA-facing ASIHPI source with the lower-level HPI transport, DSP, message, OS, and adapter-support objects into one module object.

## Important APIs/data structures

- `snd-asihpi-y` is the composite object list for the `snd-asihpi` module.
- The object list includes `asihpi.o` plus lower-level files such as `hpioctl.o`, `hpimsginit.o`, `hpicmn.o`, `hpifunc.o`, `hpidebug.o`, `hpidspcd.o`, `hpios.o`, `hpi6000.o`, `hpi6205.o`, and `hpimsgx.o`.
- `obj-$(CONFIG_SND_ASIHPI) += snd-asihpi.o` connects the module to the kernel Kconfig symbol.

## Control flow

Kbuild includes this Makefile when descending into `sound/pci/asihpi`. If `CONFIG_SND_ASIHPI` is enabled, it builds every object in `snd-asihpi-y` into the composite `snd-asihpi.o`. The composite object supplies both the ALSA PCI module entry points from `asihpi.c` and the HPI implementation required by the public functions declared in `hpi.h`.

## Dependencies

The Makefile depends on Kbuild composite-object semantics and the `CONFIG_SND_ASIHPI` configuration symbol. Its listed objects must be present in the same directory and must collectively satisfy references among the ALSA-facing driver, HPI ioctl/hwdep layer, common HPI message code, OS abstraction, DSP code loading, and adapter-specific implementations.

## Integration points

- Integrates the ASIHPI driver with the kernel build through `CONFIG_SND_ASIHPI`.
- Binds `asihpi.o` to companion HPI objects so calls such as `hpi_adapter_get_info()`, `hpi_outstream_*()`, `hpi_mixer_*()`, `asihpi_adapter_probe()`, and `asihpi_hpi_ioctl()` can resolve at link time.
- The resulting module object is named `snd-asihpi.o`, matching ALSA's sound-driver module naming convention.

## Risks

- Removing any listed HPI support object can produce unresolved symbols or a driver that probes but lacks adapter, ioctl, DSP, or message functionality.
- Adding new HPI source files without updating `snd-asihpi-y` would leave their code out of the module.
- The Makefile has no conditional sub-object selection by adapter generation, so all listed support objects are compiled when `CONFIG_SND_ASIHPI` is enabled.

## Test/build signals

- Primary signal is successful kernel/module build with `CONFIG_SND_ASIHPI=m` or `y`.
- Link-time success should prove that `asihpi.c` and `hpi.h` declarations are backed by the listed HPI implementation objects.
- Runtime smoke signals require the built module to register the ASIHPI PCI driver and expose ALSA PCM/mixer/hwdep devices when supported AudioScience hardware is present.
