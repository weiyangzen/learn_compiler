# Research: sources/linux/drivers/scsi/csiostor/Makefile

## Purpose

The csiostor `Makefile` defines how the Chelsio FCoE driver is compiled, including include paths and the object-file composition of the final `csiostor` module or built-in object.

## Important APIs and Data Structures

- `ccflags-y += -I$(srctree)/drivers/net/ethernet/chelsio/cxgb4` adds the Chelsio networking driver include directory, exposing common firmware/register definitions used by csiostor.
- `obj-$(CONFIG_SCSI_CHELSIO_FCOE) += csiostor.o` binds compilation to the Kconfig option.
- `csiostor-objs` lists the linked objects: `csio_attr.o`, `csio_init.o`, `csio_lnode.o`, `csio_scsi.o`, `csio_hw.o`, `csio_hw_t5.o`, `csio_isr.o`, `csio_mb.o`, `csio_rnode.o`, and `csio_wr.o`.

## Control Flow

When `CONFIG_SCSI_CHELSIO_FCOE` is enabled, kbuild compiles all files listed in `csiostor-objs` and links them into the composite `csiostor.o`. If the config is modular, the result becomes `csiostor.ko`; if built in, it is linked into the kernel image. The added include path is applied to csiostor compilation units.

## Dependencies

- The local Kconfig option `SCSI_CHELSIO_FCOE` controls inclusion.
- The Chelsio cxgb4 include path is required for shared T4/T5/T6 firmware, register, and hardware definitions referenced by csiostor source files.
- The object list assumes matching source files exist in the same directory.

## Integration Points

- `csio_attr.o` supplies FC transport integration.
- `csio_hw.o` and `csio_hw_t5.o` supply core hardware and chip-specific operations.
- `csio_isr.o`, `csio_mb.o`, and `csio_wr.o` provide interrupt, mailbox, and work-request machinery used by `csio_hw.c`.
- `csio_lnode.o`, `csio_rnode.o`, and `csio_scsi.o` provide local/remote FC node handling and SCSI I/O integration.
- `csio_init.o` is the likely module/PCI entry point that calls into the other modules.

## Risks

- The external include path couples this SCSI driver to Chelsio network-driver headers; header moves or API changes can break csiostor builds.
- Object order can matter for initialization sections and symbol resolution in composite drivers, so edits should preserve established kbuild patterns.
- Adding a source file without updating `csiostor-objs`, or removing one still referenced by the list, will break the build.

## Test and Build Signals

- Primary signal is successful `CONFIG_SCSI_CHELSIO_FCOE=m` and built-in compilation.
- Include-path validation is shown by successful compilation of files that include Chelsio firmware/register definitions.
- Link validation is shown by no unresolved csiostor symbols across the listed objects.
