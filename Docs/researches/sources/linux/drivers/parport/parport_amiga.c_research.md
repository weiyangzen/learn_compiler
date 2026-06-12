# Research: sources/linux/drivers/parport/parport_amiga.c

## Purpose

This file is the low-level parport driver for the Amiga built-in parallel port. It adapts Amiga CIA register behavior to the generic parport operation table and registers one platform-backed parport device.

## Important APIs/Data Structures

- `pp_amiga_ops` maps generic parport operations to Amiga-specific register accessors and generic IEEE 1284 fallback routines.
- Data access uses `ciaa.prb`; status input uses `ciab.pra & 7`; direction is controlled by `ciaa.ddrb`.
- State save/restore uses the Amiga union fields in `struct parport_state`.
- `amiga_parallel_driver` is a `platform_driver` registered via `module_platform_driver_probe()`.

## Control Flow

- `amiga_parallel_probe()` initializes data/status directions, registers a parport at `&ciaa.prb` with `IRQ_AMIGA_CIAA_FLG`, requests the IRQ using `parport_irq_handler`, announces the port, and stores it as platform driver data.
- `amiga_write_data()` and `amiga_read_data()` access `ciaa.prb`; the hardware automatically triggers `/STROBE` on data-register access.
- Control writes are effectively impossible, so `amiga_write_control()` is a no-op and `amiga_read_control()` returns a plausible fixed control state.
- `amiga_read_status()` translates CIA status bits into standard parport status flags.
- `amiga_parallel_remove()` removes the port, frees the IRQ, and drops the parport reference.

## Dependencies

- Amiga hardware definitions from `<asm/amigahw.h>`, interrupt constants from Amiga architecture headers, and platform-device APIs.
- Generic parport and IEEE 1284 fallback operations.
- Kernel IRQ, module, I/O barrier, and init APIs.

## Integration Points

- Exposed through the `platform:amiga-parallel` alias and `PARPORT_AMIGA` Kconfig option.
- Uses the core parport IRQ handler for `/ACK` interrupts.
- Provides generic compatibility, nibble, byte, EPP, and ECP operation callbacks even though the hardware has limited software control over some lines.

## Risks

- Control-line emulation is incomplete because the Amiga built-in port does not allow software to directly drive all expected PC-style control signals.
- Reading or writing data automatically strobes, which can surprise generic operations that expect data access and strobe control to be independent.
- Save/restore touches CIA registers directly and relies on memory barriers for ordering.
- Advanced IEEE 1284 modes may be constrained by the limited control-line implementation.

## Test/Build Signals

- Build signal: requires Amiga architecture symbols and `PARPORT_AMIGA`.
- Probe signal: successful registration logs `Amiga built-in port using irq`.
- Runtime signal: interrupt-driven parport clients should receive `/ACK` events through `IRQ_AMIGA_CIAA_FLG`.
- Removal signal: platform removal should call `parport_remove_port()`, `free_irq()`, and `parport_put_port()` without leaving the IRQ active.
