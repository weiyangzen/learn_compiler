# Research: sources/linux/drivers/usb/gadget/Makefile

## Purpose

`drivers/usb/gadget/Makefile` defines the top-level build rules for the Linux USB gadget subsystem. It sets optional debug compiler flags, builds the composite gadget library when selected, and descends into the UDC, function, and legacy gadget subdirectories when gadget support is enabled.

## Important APIs and Data Structures

This is a kbuild Makefile, so the important interfaces are kbuild variables and configuration symbols.

`subdir-ccflags-$(CONFIG_USB_GADGET_DEBUG) := -DDEBUG` adds `-DDEBUG` to all subdirectories when gadget debugging is enabled. `subdir-ccflags-$(CONFIG_USB_GADGET_VERBOSE) += -DVERBOSE_DEBUG` adds verbose debug compilation when the verbose option is enabled.

`obj-$(CONFIG_USB_LIBCOMPOSITE) += libcomposite.o` builds the composite gadget library object when selected. `libcomposite-y` aggregates `usbstring.o`, `config.o`, `epautoconf.o`, `composite.o`, `functions.o`, `configfs.o`, and `u_f.o` into that library.

`obj-$(CONFIG_USB_GADGET) += udc/ function/ legacy/` makes kbuild descend into the controller-driver, function-driver, and legacy-driver subdirectories when the gadget subsystem is enabled.

## Control Flow

Build flow is controlled by Kconfig symbols. If `USB_GADGET` is disabled, this Makefile does not descend into `udc/`, `function/`, or `legacy/`, and gadget controller/function objects are not considered. If `USB_GADGET` is enabled, subdirectory Makefiles decide which UDCs, functions, and legacy gadgets are built based on their own symbols.

If `USB_LIBCOMPOSITE` is enabled, kbuild links the listed component objects into `libcomposite.o`. Configfs and many modern gadget functions rely on this shared library.

Debug flag flow is inherited by subdirectories. Enabling gadget debug or verbose debug changes preprocessor behavior across gadget code, including UDC drivers, function drivers, and legacy modules.

## Dependencies

This Makefile depends on symbols defined in `drivers/usb/gadget/Kconfig` and sourced Kconfig files. `CONFIG_USB_LIBCOMPOSITE` controls the composite library. `CONFIG_USB_GADGET` controls subdirectory traversal. `CONFIG_USB_GADGET_DEBUG` and `CONFIG_USB_GADGET_VERBOSE` control compile flags.

The Makefile also depends on subordinate Makefiles under `drivers/usb/gadget/udc/`, `drivers/usb/gadget/function/`, and `drivers/usb/gadget/legacy/`. Those files contain object rules for individual controllers and functions.

## Integration Points

FOTG210 UDC integration occurs through the `udc/` subdirectory. When `USB_GADGET` and the FOTG210 UDC symbol are enabled, the UDC subdirectory Makefile is responsible for compiling the FOTG210 device-controller implementation.

Configfs-based gadget integration occurs through `libcomposite.o` and the `function/` subdirectory. The Kconfig file selects `USB_LIBCOMPOSITE` and function symbols; this Makefile builds the common library and descends to function-specific rules.

Legacy gadget integration occurs through the `legacy/` subdirectory. This keeps old monolithic gadget drivers in the same top-level build tree without mixing their object lists into the top-level Makefile.

## Risks

`subdir-ccflags` affects every gadget subdirectory. Debug macros can change logging volume, timing, and code paths globally, which matters for low-level USB controller timing. Developers should avoid assuming debug builds are behaviorally identical to production builds.

The top-level Makefile only descends into `udc/ function/ legacy/` when `USB_GADGET` is enabled. Any object that should build independently of the gadget subsystem must not be placed solely behind this rule.

The composite library object list is centralized here. Adding a new core composite helper requires updating `libcomposite-y`; adding only a Kconfig symbol or source file elsewhere will not build it.

Because controller and function object selection is delegated, missing or mismatched symbols in subdirectory Makefiles can remain invisible from this file. Build failures for FOTG210 UDC would need inspection of `udc/Makefile`, not this top-level file.

## Test and Build Signals

Build signals include successful construction of `libcomposite.o` when `CONFIG_USB_LIBCOMPOSITE` is enabled, correct descent into `udc/`, `function/`, and `legacy/` when `CONFIG_USB_GADGET` is enabled, and absence of gadget objects when it is disabled.

Debug build checks should verify that `-DDEBUG` and `-DVERBOSE_DEBUG` appear in compile commands when the corresponding Kconfig options are enabled. FOTG210-specific build checks should confirm that enabling its UDC symbol causes the `udc/` rules to compile the driver through the subdirectory traversal provided here.
