# Research: sources/linux/drivers/scsi/aha152x.h

## Purpose
`aha152x.h` defines the register map, bit fields, configuration structures, and small helper macros used by the AHA-152x/AIC-6260 SCSI driver. It is the hardware contract for `aha152x.c` and for the PCMCIA-facing probe/release/reset entry points.

## Important APIs/Data Structures
- Register macros such as `SCSISEQ`, `SXFRCTL0`, `SCSISIG`, `SSTAT0`, `SIMODE0`, `DMACNTRL0`, `DMASTAT`, and `DATAPORT` compute offsets from the per-host `HOSTIOPORT0`/`HOSTIOPORT1` aliases.
- Bit definitions cover SCSI phase signals, interrupt status and enable masks, transfer-count registers, DMA/FIFO controls, burst controls, and test/status registers.
- `GETSTCNT()` and `SETSTCNT(X)` read/write the 24-bit hardware transfer counter across `STCNT0..2`.
- `aha152x_config` decodes board configuration bits from `PORTA`/`PORTB`: target disconnect, sync negotiation, SCSI ID, IRQ selector, DMA channel, parity, and other board flags.
- `struct aha152x_setup` is the probe contract containing I/O port, IRQ, SCSI ID, reconnect/parity/synchronous flags, reset delay, extended translation, TC1550 mode, optional debug flag, and source string.
- Declares `aha152x_probe_one()`, `aha152x_release()`, and `aha152x_host_reset_host()`.

## Control Flow
This header does not implement runtime control flow, but its definitions shape the driver’s state machine. The source file uses phase constants (`P_DATAO`, `P_DATAI`, `P_CMD`, `P_STATUS`, `P_MSGO`, `P_MSGI`) to decode `SCSISIG`; interrupt masks to enable only expected controller events; and DMA/FIFO bits to configure PIO or transfer phases.

Probe and autoconfiguration use the `aha152x_config` union to interpret physical configuration registers, then fill `struct aha152x_setup`. The resulting setup is passed into `aha152x_probe_one()`, which binds these settings to a `Scsi_Host`.

## Dependencies
- Depends on Linux I/O port primitives through macros that call `inb()` and `outb()`.
- Assumes the including source defines `HOSTIOPORT0` and `HOSTIOPORT1` before using register offset macros.
- Uses `struct Scsi_Host` in function declarations and optional debug configuration under `AHA152X_DEBUG`.

## Integration Points
- Directly integrated by `aha152x.c`.
- The exported function declarations support other build variants, especially the PCMCIA stub noted in the file.
- The `AHA152X_REVID`, `AHA152X_MAXQUEUE`, and `IO_RANGE` constants feed module metadata, host-template limits, and I/O-region reservation.

## Risks
- Register macros depend on contextual `shpnt`/hostdata macros from the C file, so they are not standalone-safe.
- Hardware bit definitions are dense and reused for both read and write-to-clear semantics; misuse can acknowledge or mask the wrong interrupt.
- `aha152x_config` uses bitfields over a 16-bit value, which reflects legacy compiler/hardware assumptions.
- `SETSTCNT()` is a multi-statement macro without `do { } while (0)`, so call-site syntax must be careful.

## Test/Build Signals
- Successful compilation with `aha152x.c` confirms the contextual register macros and exported declarations are consistent.
- Runtime validation comes indirectly through port testing, IRQ verification, transfer-count handling, and proc output from the driver.
- Header-only changes should be validated by building all AHA-152x variants that include the PCMCIA path and debug option.
