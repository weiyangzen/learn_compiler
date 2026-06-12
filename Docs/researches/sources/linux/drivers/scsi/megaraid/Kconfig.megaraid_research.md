# Research: sources/linux/drivers/scsi/megaraid/Kconfig.megaraid

## Purpose

`Kconfig.megaraid` defines the kernel configuration switches for the MegaRAID driver families under the SCSI subsystem. It separates the new-generation umbrella option, common management module, mailbox controller driver, legacy PCI driver, and SAS driver.

## Important APIs/Data Structures

- `config MEGARAID_NEWGEN` is a boolean umbrella for new-generation LSI Logic RAID drivers and depends on `PCI`, `HAS_IOPORT`, and `SCSI`.
- `config MEGARAID_MM` builds the common management module as built-in or module and depends on `MEGARAID_NEWGEN`.
- `config MEGARAID_MAILBOX` builds the mailbox low-level driver and depends on `PCI`, `SCSI`, and `MEGARAID_MM`.
- `config MEGARAID_LEGACY` selects the older MegaRAID driver.
- `config MEGARAID_SAS` selects the SAS RAID module and `IRQ_POLL`.
- The help text for `MEGARAID_MAILBOX` doubles as a supported-controller list keyed by PCI vendor/device/subsystem IDs.

## Control Flow

At build configuration time:

1. A user or defconfig chooses `MEGARAID_NEWGEN` to expose the new-generation options.
2. `MEGARAID_MM` must be selected before `MEGARAID_MAILBOX`, enforcing that the mailbox driver has the common management module available.
3. The Makefile uses the resulting symbols to include `megaraid_mm.o`, `megaraid_mbox.o`, and/or SAS objects.
4. `MEGARAID_LEGACY` is independent of `MEGARAID_NEWGEN` and can be configured separately when PCI, I/O ports, and SCSI are present.

## Dependencies

- Depends on broader kernel configuration symbols: `PCI`, `HAS_IOPORT`, `SCSI`, and `IRQ_POLL`.
- Connects directly to `sources/linux/drivers/scsi/megaraid/Makefile` through `CONFIG_MEGARAID_MM`, `CONFIG_MEGARAID_MAILBOX`, and `CONFIG_MEGARAID_SAS`.
- The legacy option implies a build rule elsewhere in the SCSI driver tree because it is not represented in the listed subdirectory Makefile.

## Integration Points

- Provides menu entries and module names shown to kernel builders.
- Establishes that `megaraid_mbox` cannot be built without `megaraid_mm`, matching the source-level registration from mailbox driver to common management module.
- Documents PCI ID support for mailbox devices, aligning with the `pci_id_table_g` in `megaraid_mbox.c`.
- Exposes SAS support in the same configuration group even though the SAS implementation files are outside this work item.

## Risks

- The help text’s supported-controller list can drift from the actual PCI ID table in `megaraid_mbox.c`.
- `MEGARAID_MAILBOX` depends on `MEGARAID_MM`, so disabling the management module also disables the mailbox driver even for users who only need SCSI I/O.
- The umbrella `MEGARAID_NEWGEN` is `bool`, while the dependent drivers are `tristate`; mismatched built-in/module choices need normal Kconfig validation.
- Legacy and new-generation modules have similar names, which can confuse configuration and module-loading diagnostics.

## Test/Build Signals

- `make menuconfig` or Kconfig checks should show `MEGARAID_MM` only after `MEGARAID_NEWGEN` is enabled.
- Enabling `MEGARAID_MAILBOX=m` should build `megaraid_mm.ko` and `megaraid_mbox.ko`.
- Enabling `MEGARAID_SAS` should select `IRQ_POLL` and build the SAS object aggregate listed in the Makefile.
- A useful review signal is consistency between this file’s PCI support list and the mailbox driver’s `MODULE_DEVICE_TABLE`.
