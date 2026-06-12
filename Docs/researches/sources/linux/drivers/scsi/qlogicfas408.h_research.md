# Research: sources/linux/drivers/scsi/qlogicfas408.h

## Purpose

This header defines the public interface and hardware configuration contract for the shared QLogic FAS408 SCSI controller implementation. It is included by wrapper drivers and by `qlogicfas408.c` itself to agree on tuning macros, private host state, register-bank selection, watchdog timing, helper accessors, and exported function prototypes.

## Important APIs/Data Structures

- Configuration macros: `QL_TURBO_PDMA`, `QL_ENABLE_PARITY`, `QL_RESET_AT_START`, `XTALFREQ`, `SLOWCABLE`, `FASTSCSI`, `FASTCLK`, `SYNCXFRPD`, and `SYNCOFFST`.
- `struct qlogicfas408_priv`: stores I/O port, initiator ID, abort/reset flag, IRQ, interrupt type, info text, active `scsi_cmnd`, back pointer to `Scsi_Host`, and linked-list pointer for wrappers.
- `REG0` and `REG1`: register-bank selection macros that directly read and write controller I/O ports using local `qbase` and `int_type` variables.
- `WATCHDOG`: timeout constant used by polling waits in the implementation.
- `get_priv_by_cmd()` and `get_priv_by_host()`: macros that recover host-private state from SCSI command or host data.
- Function prototypes for queueing, IRQ handling, BIOS geometry, abort/reset, info, detection, setup, chip-type lookup, and interrupt disabling.

## Control Flow

The header has no independent runtime flow, but its macros participate directly in driver control flow. `REG0` and `REG1` expand into port operations at call sites, and `get_priv_by_*` macros determine how callbacks reach per-host state. The configuration constants feed setup, command issue, transfer timing, parity, and reset behavior in `qlogicfas408.c`.

## Dependencies

The header assumes inclusion in code that already has definitions for SCSI types such as `struct scsi_cmnd`, `struct Scsi_Host`, `struct scsi_device`, `struct gendisk`, and `sector_t`, plus port I/O helpers such as `inb()` and `outb()` for the register macros.

## Integration Points

- Wrapper drivers include this header to allocate the correct private data size and call setup/detect/interrupt functions.
- The SCSI midlayer sees the declared callbacks through host templates.
- The register macros are the low-level integration point with FAS408 hardware register maps.
- Exported function declarations match the symbols exported by `qlogicfas408.c` for modular reuse.

## Risks

- `REG0` and `REG1` depend on local variable names (`qbase`, `int_type`), which makes call sites fragile and easy to misuse.
- Hardware tuning macros are compile-time constants; changing them affects all users and may trade performance for stability.
- `get_priv_by_*` casts into `hostdata[0]`; this requires wrappers to allocate exactly compatible private storage.
- `WATCHDOG` is documented as microseconds, while implementation compares it to `jiffies`; any timing mismatch could affect timeout behavior.
- The header exposes old hardware assumptions and PCMCIA/ISA sharing through a broad interface rather than a narrow opaque abstraction.

## Test/Build Signals

- Compilation of `qlogicfas408.c` and wrapper drivers validates prototypes and macro dependencies.
- Sparse or compiler warnings around pointer casts, missing declarations, or macro use would signal integration drift.
- Hardware runtime tests indirectly validate the configuration macros through successful detection, command transfer, and interrupt handling.
