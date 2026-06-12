# Research: sources/linux/drivers/parport/parport_gsc.h

## Purpose

This header supplies register definitions, private state, and inline accessors for the PA-RISC GSC/LASI parport driver. It abstracts memory-mapped GSC byte I/O into the generic parport data, control, status, direction, and IRQ operations used by `parport_gsc.c`.

## Important APIs/Data Structures

- Register macros `DATA(p)`, `STATUS(p)`, `CONTROL(p)`, `EPPADDR(p)`, and `EPPDATA(p)` derive port register addresses from `p->base`.
- `struct parport_gsc_private` stores cached control register contents, writable-bit mask, PWord metadata placeholders, and a future DMA device pointer.
- Inline operations include `parport_gsc_write_data()`, `parport_gsc_read_data()`, control read/write/frob helpers, status read, IRQ enable/disable, and data direction changes.
- `parport_readb` and `parport_writeb` map to `gsc_readb`/`gsc_writeb` unless artificial delay is enabled.

## Control Flow

- Data accessors directly read or write the data register.
- `__parport_gsc_frob_control()` updates the cached control value, applies the writable mask, writes hardware, and returns the new value.
- Direction helpers set or clear bit `0x20` through the private control frob path.
- Public control write/frob helpers restrict changes to standard parport control bits and warn if callers try to use the old bit-5 direction convention.
- IRQ helpers set or clear control bit `0x10`.

## Dependencies

- GSC I/O accessors from `<asm/io.h>`.
- Delay support if `DELAY_TIME` is set.
- The generic `struct parport`, `struct pardevice`, and `struct parport_state` contracts are provided by including users.

## Integration Points

- Included by `parport_gsc.c`, which installs these functions in `parport_gsc_ops`.
- Extern declarations expose state save/restore and resource/use-count hooks expected by related GSC parport code.
- The cached control register is used because not all PC-style control bits are reliably readable from hardware.

## Risks

- The private `ctr` cache must stay synchronized with hardware writes; direct hardware writes outside these helpers would desynchronize control reads.
- Writable-bit masking changes behavior after PS/2 detection marks the direction bit unwritable.
- The compatibility warning path references `p->cad->name`; callers must have a current attached device when exercising old direction-bit usage.
- Several extern declarations are not implemented in the listed file, so consumers outside this subset may provide or depend on them.

## Test/Build Signals

- Build signal: `parport_gsc.c` should compile with all inline helpers and `struct parport_gsc_private` visible.
- Runtime signal: control readback should reflect the cached value, while status reads should reflect hardware.
- Direction signal: PS/2 reverse/forward operations should toggle bit `0x20` only when writable.
