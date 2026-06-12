# Research: sources/linux/arch/um/drivers/Kconfig

## Purpose
Configuration menu for UML character, network, RTC, and PCI-adjacent driver options.

## Important APIs/data structures
Defines feature symbols such as `SSL`, `NULL_CHAN`, `PORT_CHAN`, `PTY_CHAN`, `TTY_CHAN`, `UML_SOUND`, `UML_NET_VECTOR`, `UML_RTC`, and the PCI-over-virtio or VFIO toggles.

## Control flow
Kconfig groups the character-device backends first, then the vector network section, then standalone device toggles. String configs like `CON_ZERO_CHAN`, `CON_CHAN`, and `SSL_CHAN` feed runtime defaults used by the console and serial drivers.

## Dependencies
Depends on generic kernel features like `NET`, `SOUND`, `RTC_CLASS`, and `PM_SLEEP`. The selected symbols are consumed by `drivers/Makefile` and by source files such as `stdio_console.c`, `ssl.c`, `hostaudio_kern.c`, `vector_kern.c`, and `rtc_kern.c`.

## Integration points
This file ties the UML command-line channel framework to compile-time backend availability. It is also the only source of the default channel strings compiled into the console and serial drivers.

## Risks
Because disabled backends are still recognized by `chan_kern.c` through stub ops under `CONFIG_NOCONFIG_CHAN`, changing defaults can move failures from build time to runtime. Transport capability promises for vector I/O also have host-kernel and libc prerequisites.

## Test/build signals
Signals are menu visibility, correct default strings in built binaries, and expected object inclusion from the driver makefile.
