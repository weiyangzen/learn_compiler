# Research: sources/linux/arch/arm/mach-omap1/io.c

## Purpose
Core OMAP1 I/O mapping and raw register-access layer. It sets up the common virtual mappings for OMAP1 peripheral and DSP regions, performs very early bridge configuration, and exports convenience read/write helpers for physical OMAP1 registers.

## Important APIs/Data Structures
- `omap1_io_desc[]`: `map_desc` array for the main OMAP1 I/O window and DSP/DSPREG spaces.
- Early/late hooks `omap1_map_io()`, `omap1_init_early()`, and `omap1_init_late()`.
- Exported accessors `omap_readb/w/l` and `omap_writeb/w/l`.

## Control Flow
- `omap1_map_io()` installs the static mappings.
- `omap1_init_early()` identifies the CPU via `omap_check_revision()` and clears two TIPB control registers per the SYS_1 erratum comment.
- `omap1_init_late()` delegates to optional serial-wakeup setup.
- Exported raw accessors translate physical OMAP register addresses through `OMAP1_IO_ADDRESS`.

## Dependencies
- Depends on `iomap.h`, `common.h`, and `tc.h`.
- Used by nearly every raw-register consumer in this subset, including clock, IRQ, OCPI, board files, and identification logic.

## Integration Points
- Board files invoke `omap1_map_io()` directly from their `MACHINE_START()` descriptors or extend it with additional `iotable_init()` calls.
- The raw accessors are the common glue between high-level board logic and low-level register definitions in `hardware.h`.

## Risks
- The exported accessors are convenient but bypass `ioremap`, and the file itself notes that direct `ioremap + __raw_read/write` is preferable where possible.
- Early TIPB register writes are hardware-workaround driven; removing them could reintroduce posted-write abort issues.

## Test/Build Signals
- Build signal is successful linkage of the exported raw I/O symbols.
- Runtime signals include correct machine boot, accurate revision detection, and stable low-level register access throughout later init.
