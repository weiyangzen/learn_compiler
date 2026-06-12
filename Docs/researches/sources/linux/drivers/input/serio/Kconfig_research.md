# Research: sources/linux/drivers/input/serio/Kconfig

## Purpose
Defines kernel configuration options for the serio subsystem and individual serio controller/client drivers. It controls which PS/2, serial, raw, platform, and virtual serio drivers can be built.

## Important APIs/Data Structures
This is Kconfig data rather than C code. Important symbols include `SERIO`, `ARCH_MIGHT_HAVE_PC_SERIO`, `SERIO_I8042`, `SERIO_SERPORT`, `SERIO_AMBAKMI`, `SERIO_GSCPS2`, `SERIO_ALTERA_PS2`, `SERIO_AMS_DELTA`, `SERIO_ARC_PS2`, `SERIO_APBPS2`, `SERIO_LIBPS2`, `SERIO_RAW`, and other platform drivers. The `if SERIO` block gates nearly all child options.

## Control Flow
Kconfig evaluation starts with the top-level `SERIO` tristate. If enabled, platform and protocol options become selectable subject to dependencies such as `ARM_AMBA`, `GSC`, `HAS_IOMEM`, `OF`, `MACH_AMS_DELTA`, `TTY`, `PCI`, and architecture symbols. Help text documents module names and intended hardware.

## Dependencies
Depends on the kernel Kconfig language and symbols provided by architecture, bus, GPIO, TTY, PCI, Hyper-V, and platform code. This file pairs with the local `Makefile` to turn selected symbols into object files.

## Integration Points
The listed drivers in this work item map to Kconfig symbols: `SERIO_AMBAKMI`, `SERIO_GSCPS2`, `SERIO_ALTERA_PS2`, `SERIO_AMS_DELTA`, `SERIO_ARC_PS2`, and `SERIO_APBPS2`. `SERIO` itself builds the core `serio.o` object and gates the driver menu.

## Risks
Incorrect dependencies can expose drivers on platforms where required bus or I/O APIs are unavailable, or hide drivers from valid builds. Defaults of `y` for some architecture-specific drivers affect built-in kernel size and probe behavior. Help text/module names must stay aligned with Makefile targets.

## Test/Build Signals
Build validation is Kconfig parsing plus matrix builds with relevant symbols as `y`, `m`, and `n`. The strongest local signal is consistency with `sources/linux/drivers/input/serio/Makefile`, where each `CONFIG_SERIO_*` symbol maps to the expected object.
