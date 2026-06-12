# Research: sources/linux/drivers/usb/c67x00/Makefile

## Purpose
This Makefile builds the Cypress C67X00 USB host-controller driver composite object when `CONFIG_USB_C67X00_HCD` is enabled.

## Important APIs and Data Structures
The Kbuild target is `obj-$(CONFIG_USB_C67X00_HCD) += c67x00.o`. The composite object `c67x00-y` is assembled from `c67x00-drv.o`, `c67x00-ll-hpi.o`, `c67x00-hcd.o`, and `c67x00-sched.o`.

## Control Flow
When the C67x00 host-controller symbol is selected, Kbuild descends into this directory and links the listed objects into a single `c67x00` module or built-in object. The common platform driver, low-level HPI access layer, host-controller registration, and scheduler are therefore delivered as one unit.

## Dependencies
This Makefile depends on `CONFIG_USB_C67X00_HCD` being defined by USB host-controller Kconfig and on all four listed C source files being present. The research scope includes three of the four implementation files and the HCD header; `c67x00-sched.c` is referenced by the build but not part of this work item.

## Integration Points
The top-level USB Makefile routes `CONFIG_USB_C67X00_HCD` to this directory. The linked object exports the platform driver named `c67x00`, low-level HPI helpers, HCD hooks, and scheduler functions as one driver binary.

## Risks
Because scheduler code is part of the composite object, missing or incompatible scheduler symbols break linkage for functions declared in `c67x00-hcd.h`. Build changes must keep the common driver, HPI layer, and HCD in the same composite object because they use internal cross-file symbols.

## Test and Build Signals
Build validation should enable `USB_C67X00_HCD` as both built-in and module. Link success confirms that `c67x00_sched_*`, HPI helpers, and HCD entry points resolve inside `c67x00.o`.
