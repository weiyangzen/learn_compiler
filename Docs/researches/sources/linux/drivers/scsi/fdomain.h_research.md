# Research: sources/linux/drivers/scsi/fdomain.h

## Purpose

`fdomain.h` is the shared hardware and front-end interface header for the Future Domain SCSI driver. It defines I/O region sizes, per-command phase flags, adapter register offsets and bit masks, PM ops linkage, and the exported create/destroy prototypes used by the ISA and PCI bus drivers.

## Important APIs/Data Structures

- `FDOMAIN_REGION_SIZE` and `FDOMAIN_BIOS_SIZE` define I/O and BIOS signature resource sizes.
- Phase flags such as `in_arbitration`, `in_selection`, `in_other`, `disconnect`, `aborted`, and `sent_ident` are stored in the command private phase field by `fdomain.c`.
- Register definitions cover SCSI data, bus status/control, adapter status/control, interrupt control/condition, FIFO status/control/count, ID registers, loopback, and configuration registers.
- Bit masks describe SCSI bus lines (`BSTAT_*`, `BCTL_*`), adapter status (`ASTAT_*`, `ASTAT3_*`), interrupts (`ICTL_*`, `IRQ_*`), adapter control (`ACTL_*`, `ACTL2_*`), mode control (`MCTL_*`), and configuration (`CFG1_*`, `CFG2_*`).
- `FDOMAIN_PM_OPS` resolves to the driver's PM ops when sleep PM is enabled, otherwise `NULL`.
- Public functions are `fdomain_create()` and `fdomain_destroy()`.

## Control Flow

The header has no standalone control flow. The ISA front end uses BIOS size, I/O region size, and configuration register masks during probing. The PCI front end uses the region size indirectly through shared core behavior. The core driver uses the register and bit definitions throughout reset, arbitration, selection, FIFO transfer, interrupt handling, and PM resume.

## Dependencies

The header assumes kernel bit macros, device PM types, and SCSI host declarations are available from including files. It is intentionally shared by bus-specific front ends and the common driver core.

## Integration Points

- Included by `fdomain.c`, `fdomain_isa.c`, and `fdomain_pci.c`.
- Provides the only local contract between bus probes and the common driver core.
- PM macro is embedded in both ISA and PCI driver structures.

## Risks

- Register offsets intentionally overlap for read/write semantics; misuse of read-only vs write-only aliases could alter hardware state.
- Some registers are absent on older chips, as noted in comments; core code must keep chip checks aligned with those limitations.
- Phase flag values are shared with per-command state but not strongly typed, so accidental bit reuse would break the phase machine.
- `FDOMAIN_PM_OPS` depends on `CONFIG_PM_SLEEP`; front ends must tolerate `NULL`.

## Test/Build Signals

- Build success of all three Future Domain source files confirms register and prototype visibility.
- Runtime validation is indirect through successful ISA/PCI probe, reset, command completion, and resume behavior using these constants.
