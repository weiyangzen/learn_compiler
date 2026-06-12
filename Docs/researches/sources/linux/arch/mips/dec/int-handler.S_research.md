# Research: sources/linux/arch/mips/dec/int-handler.S

## Purpose
- Provides the low-level DECstation interrupt dispatch assembly path, including controller-cascade handling and priority resolution before handing an IRQ number to C code.

## Important APIs and Data Structures
- The main entry point is `plat_irq_dispatch`.
- Helper entry points exported for dispatch tables include `kn02_io_int`, `kn02xa_io_int`, `kn03_io_int`, `cpu_all_int`, `kn02_all_int`, `asic_all_int`, `asic_dma_int`, `dec_intr_unimplemented`, and `asic_intr_unimplemented`.
- Uses `cpu_mask_nr_tbl` and `asic_mask_nr_tbl` built by `dec/setup.c` to map pending-bit masks to either IRQ numbers or secondary dispatch routines.

## Control Flow
- The handler reads CP0 cause/status, masks pending bits, optionally fast-paths the FPU line, then walks `cpu_mask_nr_tbl` until a matching priority mask is found.
- For cascade entries, the code jumps into controller-specific routines that read KN02 CSR or IOASIC status/mask registers, apply software masking, and then repeat the same priority-table walk against `asic_mask_nr_tbl`.
- Final IRQ numbers are passed to `dec_irq_dispatch()` in C; unimplemented routes intentionally panic with diagnostic text.

## Dependencies
- Depends on MIPS exception/stackframe assembly helpers and on machine-specific CSR/IOASIC register definitions.

## Integration Points
- Works with priority tables and IRQ numbering created in `dec/setup.c`.
- Hands the final IRQ to `dec_irq_dispatch()` for generic Linux handling.

## Risks
- The table-driven scheme assumes the tables are initialized correctly for the detected machine; wrong table content routes interrupts to the wrong handlers or panics.
- Assembly dispatch only handles one interrupt per entry for latency reasons, relying on retriggering for additional pending lines.

## Test/Build Signals
- Runtime signals are correct prioritization across CPU, CSR, and IOASIC sources and absence of spurious/unimplemented traps under normal load.
