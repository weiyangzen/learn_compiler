# Research: sources/linux/drivers/comedi/Makefile

## Purpose
This Makefile is the build map for the Comedi subsystem. It assembles the core `comedi` object, conditionally adds bus-interface helpers, and descends into the `kcomedilib/` and `drivers/` subdirectories.

## Important APIs/Data Structures
- `comedi-y` defines the core built-in object list: `comedi_fops.o`, `range.o`, `drivers.o`, and `comedi_buf.o`.
- `comedi-$(CONFIG_PROC_FS)` optionally adds `proc.o`.
- `obj-$(CONFIG_COMEDI_PCI_DRIVERS)`, `obj-$(CONFIG_COMEDI_PCMCIA_DRIVERS)`, and `obj-$(CONFIG_COMEDI_USB_DRIVERS)` control bus helper objects.
- `ccflags-$(CONFIG_COMEDI_DEBUG) := -DDEBUG` injects subsystem-wide debug compilation.

## Control Flow
- If `CONFIG_COMEDI` is enabled, the build emits `comedi.o` from the listed composite objects and then enters `kcomedilib/` and `drivers/`.
- Separately enabling PCI/PCMCIA/USB driver families adds `comedi_pci.o`, `comedi_pcmcia.o`, and `comedi_usb.o` alongside the core.

## Dependencies
- Directly consumes Kconfig symbols defined in `drivers/comedi/Kconfig`.
- Depends on kbuild composite-object behavior for `comedi-y` assembly.

## Integration Points
- Couples `comedi_fops.c` and `comedi_buf.c` into the core character-device implementation.
- Makes `comedi_pci.c` a reusable support object for PCI low-level drivers selected under `CONFIG_COMEDI_PCI_DRIVERS`.
- Recurses into the Comedi library and low-level driver directories, so it is the bridge between subsystem core and hardware-specific modules.

## Risks
- The file is small but central; mismatches between Kconfig symbols and object lists would silently drop support code from builds.
- Debug behavior is controlled globally with `-DDEBUG`, which can materially change logging volume across all core files.

## Test/Build Signals
- The strongest signals are structural: `CONFIG_COMEDI` builds the core, `CONFIG_PROC_FS` adds proc support, and bus-family configs build the corresponding helper objects.
- Because the file is pure build glue, validation is primarily successful object generation and link completeness rather than runtime behavior.
