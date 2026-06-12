# Research: sources/linux/drivers/misc/ocxl/Makefile

## Purpose
This Makefile defines the object composition of the OCXL driver. It links many OCXL subsystem translation units into one `ocxl` module or built-in object when `CONFIG_OCXL` is enabled.

## Important APIs/data structures
The aggregate object list `ocxl-y` includes `main.o`, `pci.o`, `config.o`, `file.o`, `pasid.o`, `mmio.o`, `link.o`, `context.o`, `afu_irq.o`, `sysfs.o`, `trace.o`, and `core.o`. `obj-$(CONFIG_OCXL) += ocxl.o` selects the aggregate. `CFLAGS_trace.o := -I$(src)` ensures tracepoint code can include local `trace.h`.

## Control flow
Kbuild compiles the listed source files and links them into `ocxl.o`. If `CONFIG_PPC_WERROR` is enabled, the directory adds `-Werror` through `ccflags`.

## Dependencies
The Makefile depends on `CONFIG_OCXL` and optionally `CONFIG_PPC_WERROR`. Source-level dependencies include OCXL internal headers, PowerNV/OpenCAPI architecture helpers, PCI, char-device, sysfs, and tracepoint infrastructure.

## Integration points
The files researched in this work item are only part of the aggregate. `config.o`, `file.o`, `context.o`, `afu_irq.o`, and `core.o` interact with unlisted components such as PCI probing, PASID/ACTAG allocation, MMIO, sysfs, link management, and tracepoints.

## Risks
Because `ocxl.o` is a multi-object driver, missing any object from `ocxl-y` can break symbol resolution. Tracepoint include flags are special; changing trace file naming or include paths requires updating this Makefile.

## Test/build signals
The main signal is successful link of `ocxl.o` with all listed objects. With `CONFIG_PPC_WERROR`, warnings become build failures. Runtime signal is module load and device registration driven by the aggregate driver.
