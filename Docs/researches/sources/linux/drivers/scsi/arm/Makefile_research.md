# Research: sources/linux/drivers/scsi/arm/Makefile

## Purpose
This Makefile maps Acorn ARM SCSI Kconfig symbols to the object files that should be built for each host adapter driver.

## Important APIs/Data Structures
- `acornscsi_mod-objs := acornscsi.o acornscsi-io.o` defines the composed object for the Acorn aka30 driver.
- `obj-$(CONFIG_SCSI_ACORNSCSI_3) += acornscsi_mod.o queue.o msgqueue.o` builds the Acorn driver with shared queue and message queue helpers.
- `CONFIG_SCSI_ARXESCSI`, `CONFIG_SCSI_CUMANA_2`, `CONFIG_SCSI_POWERTECSCSI`, and `CONFIG_SCSI_EESOXSCSI` each build their adapter object plus shared `fas216.o`, `queue.o`, and `msgqueue.o`.
- `CONFIG_SCSI_CUMANA_1` builds `cumana_1.o`.
- `CONFIG_SCSI_OAK1` builds `oak.o`.

## Control Flow
There is no runtime control flow. Kbuild evaluates each `obj-$(CONFIG_...)` assignment and includes the corresponding objects when the symbol is `y` or `m`. The `acornscsi_mod-objs` composite line causes `acornscsi.o` and the assembly-derived `acornscsi-io.o` object to be linked into one driver object.

## Dependencies
This file depends on the Kconfig symbols defined in the sibling `Kconfig`. It assumes the listed C and assembly source files exist in the same directory. Drivers using the FAS216 core also depend on the shared `fas216.o`, `queue.o`, and `msgqueue.o` support objects.

## Integration Points
- The `acornscsi-io.S` assembly helper is integrated only through `acornscsi_mod.o`.
- Shared queue/message helpers are linked into multiple drivers when those drivers are selected, so changes to helper object selection affect several adapters.
- The Makefile is the build bridge between Acorn SCSI configuration symbols and actual objects presented to the kernel link.

## Risks
- If multiple selected drivers are built into the same image, shared objects such as `queue.o` and `msgqueue.o` may be requested by more than one `obj-y` line; Kbuild handles duplicates, but symbol ownership should remain clean.
- Removing `acornscsi-io.o` from the composite object would break the optimized data transfer entry points expected by the Acorn SCSI driver.
- The FAS216-based drivers rely on the same helper objects; build failures in a shared helper can break several Kconfig combinations.

## Test/Build Signals
- Build with each Acorn SCSI Kconfig symbol as `y` and `m` to verify object composition.
- Specifically check `CONFIG_SCSI_ACORNSCSI_3=m` produces an `acornscsi_mod` module containing both `acornscsi.o` and `acornscsi-io.o`.
- Build combinations with several FAS216-based drivers enabled to catch duplicate-symbol or missing-helper issues.
