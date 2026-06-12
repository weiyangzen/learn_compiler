# Research: sources/linux/drivers/scsi/fdomain_isa.c

## Purpose

`fdomain_isa.c` is the ISA front end for the Future Domain TMC-16x0 SCSI driver. It handles module-parameter probing, BIOS signature probing, supported I/O port probing, resource reservation, IRQ/SCSI ID detection, and registration with the ISA bus framework before delegating adapter operation to `fdomain.c`.

## Important APIs/Data Structures

- Module parameter arrays `io`, `irq`, and `scsi_id` allow up to four manually specified boards.
- Probe tables include BIOS `addresses`, supported I/O `ports`, IRQ decoding table `irqs`, and a `signatures[]` table with BIOS strings, offsets, lengths, default SCSI IDs, and optional base-address offsets.
- `fdomain_isa_match()` performs automatic BIOS/port probing.
- `fdomain_isa_param_match()` performs module-parameter-driven probing.
- `fdomain_isa_remove()` tears down a matched adapter.
- `fdomain_isa_driver` registers match/remove callbacks and PM ops.
- `fdomain_isa_init()` selects automatic or parameter match mode and calls `isa_register_driver()`.

## Control Flow

On module init, the driver uses parameter probing if `io[0]` is set; otherwise it probes BIOS addresses first and I/O ports second. Automatic probing maps a BIOS region, scans known signatures, extracts the I/O base from BIOS when available, or saves the signature for later port probing when the BIOS lacks a base. It reserves the I/O region, decodes the IRQ from `REG_CFG1`, applies the signature's default SCSI ID if known, then calls `fdomain_create()`. Parameter probing reserves the user-specified I/O base, uses the specified IRQ or decodes it from hardware, and passes the requested SCSI ID to `fdomain_create()`.

Remove obtains the `Scsi_Host` from device driver data, calls `fdomain_destroy()`, releases the I/O region, and clears driver data. Module exit unregisters the ISA driver.

## Dependencies

The file depends on kernel module, I/O memory mapping, ISA bus, SCSI host types, BIOS signature checking, port I/O, and shared definitions from `fdomain.h`.

## Integration Points

- Delegates all adapter operation to `fdomain_create()` and `fdomain_destroy()`.
- Shares PM behavior via `FDOMAIN_PM_OPS`.
- Uses `REG_CFG1`, `CFG1_IRQ_MASK`, and region/BIOS sizes from `fdomain.h`.
- Registers as the `fdomain_isa` ISA driver.

## Risks

- Automatic probing uses a static `saved_sig` to carry BIOS information into later port scans; multiple unusual boards could confuse SCSI ID selection.
- The driver reserves I/O ports before calling `fdomain_create()`; all failure paths must release the region.
- Parameter `scsi_id` defaults to zero, while the module description says default 7; the core only overrides `this_id` when nonzero, so default behavior comes from the SCSI host template.
- BIOS signature probing intentionally excludes older incompatible boards; a false-positive signature or base read could probe unsupported hardware.

## Test/Build Signals

- Build signals include ISA bus API availability and successful linkage to shared `fdomain` symbols.
- Probe tests should cover automatic BIOS base extraction, automatic port scan after BIOS without base, manual `io`/`irq`/`scsi_id`, busy I/O region rejection, and no-signature fallback.
- Remove testing should confirm `fdomain_destroy()` and `release_region()` run exactly once per matched board.
