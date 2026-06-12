# Research: sources/linux/drivers/parport/parport_gsc.c

## Purpose

This file implements PC-style parallel-port support for HP PA-RISC GSC/LASI-integrated hardware. It probes the memory-mapped port, detects SPP and PS/2-style tristate support, registers a parport, and binds the result to the PA-RISC device model.

## Important APIs/Data Structures

- `parport_gsc_ops` provides the generic parport operation table using inline accessors from `parport_gsc.h` plus IEEE 1284 fallback operations.
- `struct parport_gsc_private` stores the cached control register and writable-bit mask.
- `clear_epp_timeout()`, `parport_SPP_supported()`, and `parport_PS2_supported()` perform hardware detection and mode capability setup.
- `parport_gsc_probe_port()` allocates private data and a copied operation table, probes the port, registers it, requests IRQs, and announces it.
- `parport_driver` is a PA-RISC driver for `HPHW_FIO` sversion `0x74`.

## Control Flow

- `parport_gsc_init()` registers the PA-RISC driver.
- `parport_init_chip()` verifies an IRQ, computes the parport offset from the device HPA, optionally initializes enhanced bidirectional mode, probes the port, increments a count on success, and stores the parport as device driver data.
- The probe path creates a temporary `struct parport` for direct register tests before registering the final parport with the core.
- SPP detection clears possible EPP timeout state and tests control or data register readback.
- PS/2 detection tries reverse direction and checks whether data readback changes, then either sets `PARPORT_MODE_TRISTATE` or marks the direction bit unwritable.
- Removal unregisters the port, frees IRQ and private data, drops the parport reference, and frees the copied operation table.

## Dependencies

- PA-RISC device APIs, GSC memory access, PDC validity checks, and CPU type data.
- Local `parport_gsc.h` for register offsets and inline accessors.
- Generic parport core APIs and IEEE 1284 fallback routines.
- Kernel IRQ, allocation, module, and init APIs.

## Integration Points

- Selected by hidden `PARPORT_GSC`, defaulting to `GSC`.
- Binds to PA-RISC FIO devices and contributes a standard `struct parport` to the shared parport subsystem.
- Uses `parport_irq_handler` when a hardware IRQ can be requested.
- Shares IEEE 1284 generic routines with other low-level parport drivers.

## Risks

- Detection writes directly to hardware registers and assumes the temporary parport structure is sufficient for low-level accessors.
- Enhanced mode setup depends on CPU type and `pdc_add_valid(port + 4)`, so old ASP-class machines intentionally lack enhanced mode support.
- If IRQ request fails, the driver falls back to polled operation, which may change performance and wait behavior.
- The copied `ops` table is freed on removal with a comment warning that cached pointers would be unsafe.

## Test/Build Signals

- Build signal: requires PA-RISC/GSC headers and `PARPORT_GSC`.
- Probe signal: successful registration logs `PC-style at 0x...` with modes such as `PCSPP` and `TRISTATE`.
- Runtime signal: SPP data/control readback and PS/2 direction tests determine advertised modes.
- Removal signal: unregistering should release IRQ, private data, parport reference, and operation table exactly once.
