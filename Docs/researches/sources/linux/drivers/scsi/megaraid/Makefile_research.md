# Research: sources/linux/drivers/scsi/megaraid/Makefile

## Purpose

This Makefile maps MegaRAID Kconfig symbols to object files in the `drivers/scsi/megaraid` subdirectory. It is the build glue for the common management module, mailbox driver, and SAS driver aggregate.

## Important APIs/Data Structures

- `obj-$(CONFIG_MEGARAID_MM) += megaraid_mm.o` builds the management module.
- `obj-$(CONFIG_MEGARAID_MAILBOX) += megaraid_mbox.o` builds the mailbox low-level driver.
- `obj-$(CONFIG_MEGARAID_SAS) += megaraid_sas.o` builds the SAS driver as a multi-object module.
- `megaraid_sas-objs` lists SAS implementation objects: `megaraid_sas_base.o`, `megaraid_sas_fusion.o`, `megaraid_sas_fp.o`, and `megaraid_sas_debugfs.o`.

## Control Flow

During kernel build:

1. Kbuild expands each `obj-$()` assignment based on resolved Kconfig symbols.
2. If mailbox support is enabled, `megaraid_mbox.c` compiles into `megaraid_mbox.o`.
3. If the common management module is enabled, `megaraid_mm.c` compiles into `megaraid_mm.o`.
4. If SAS support is enabled, Kbuild links the listed SAS objects into `megaraid_sas.o`.

## Dependencies

- Depends on `Kconfig.megaraid` symbols for inclusion.
- The mailbox object source includes `mega_common.h`, `mbox_defs.h`, and `megaraid_ioctl.h`.
- The management object source includes `megaraid_mm.h`, which pulls in `mbox_defs.h` and `megaraid_ioctl.h`.
- SAS sources are referenced but outside the listed research scope.

## Integration Points

- Connects the new-generation mailbox driver to the management module at build time through their respective objects.
- Uses the kernel’s standard recursive Kbuild object aggregation for the SAS module.
- Does not include a rule for the legacy `megaraid.h`-based driver, indicating that legacy build wiring is elsewhere in the broader SCSI tree.

## Risks

- `CONFIG_MEGARAID_MAILBOX` depends on `CONFIG_MEGARAID_MM` in Kconfig, but this Makefile does not enforce ordering itself; source-level symbol resolution relies on Kconfig correctness.
- Referenced SAS object names must stay synchronized with actual files or builds will fail.
- The Makefile is intentionally sparse; any source rename requires synchronized updates in Kconfig, module metadata, and this file.

## Test/Build Signals

- `CONFIG_MEGARAID_MM=m` should produce `megaraid_mm.ko`.
- `CONFIG_MEGARAID_MAILBOX=m` should produce `megaraid_mbox.ko`, with exported symbols from the management module available.
- `CONFIG_MEGARAID_SAS=m` should link all four SAS object parts into one module.
- Build failures here are usually missing object files, unresolved exported symbols, or configuration dependency mismatches.
