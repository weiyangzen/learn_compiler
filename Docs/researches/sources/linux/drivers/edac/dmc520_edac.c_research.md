# Research: sources/linux/drivers/edac/dmc520_edac.c

## Purpose
This file implements an interrupt-driven EDAC driver for Arm’s DMC-520 memory controller. It discovers available IRQ lines, initializes DIMM metadata from controller configuration registers, and reports DRAM correctable and uncorrectable ECC events through the EDAC MC core.

## Important APIs/data structures
- `struct dmc520_edac`: per-controller private state containing register base, IRQ masks/IDs, memory width in bytes, and a spinlock protecting concurrent writes to the MC error descriptor.
- `struct ecc_error_info`: decoded row/column/bank/rank capture used to build human-readable fault messages.
- `dmc520_irq_configs[]`: mapping from platform IRQ names to controller interrupt mask bits.
- `dmc520_get_dram_ecc_error_count()`: reads and clears rank-bucketed ECC counters from two 32-bit halves, summing per-byte counts.
- `dmc520_get_dram_ecc_error_info()`: decodes the controller’s low/high error info registers if their valid bits are set.
- `dmc520_handle_dram_ecc_errors()`: packages count plus location information and reports via `edac_mc_handle_error()`.
- Helper decoders translate register fields into `scrub_type`, memory type, device width, rank count, and rank size.

## Control flow
- `dmc520_edac_probe()` enumerates named IRQs from the platform device, requiring at least one valid interrupt source.
- Probe maps registers, verifies ECC is enabled in `FEATURE_CONFIG`, allocates an `mci`, fills capability fields, derives memory width/type/rank geometry, and initializes csrows/DIMMs.
- The driver clears pending interrupt status and resets DRAM CE/UE counters before registering shared IRQ handlers.
- Each platform IRQ is wired to `dmc520_isr()`, which looks up the corresponding mask and forwards handling to `dmc520_edac_dram_all_isr()`.
- The DRAM ISR checks interrupt status bits, dispatches separate CE/UE handlers, and each handler reports errors then writes `INTERRUPT_CLR` for the specific mask.
- After successful `edac_mc_add_mc()`, probe enables the discovered interrupt mask bits and leaves the controller in interrupt mode.
- Remove disables interrupts, frees IRQs, unregisters the `mci`, and releases memory.

## Dependencies
- EDAC MC core APIs and `edac_mc.h`.
- Platform resources and named IRQ lookup.
- Register bitfield decoding through `FIELD_GET()`.
- Spinlocks because multiple IRQ lines can converge on shared EDAC reporting state.

## Integration points
- The driver exposes one chip-select layer sized from `dmc520_get_rank_count()`, so controller topology is directly derived from runtime hardware configuration.
- `mci->scrub_mode` is tied to hardware scrub register state, allowing generic EDAC sysfs to reflect the controller’s scrub mode.
- Error strings contain rank/bank/row/column detail, but the EDAC report uses logical top-layer rank only; PFN reconstruction is not attempted.

## Risks
- The code only handles DRAM ECC interrupt classes even though the hardware advertises ten interrupt sources; other errors are discovered but not decoded into EDAC reports.
- If multiple IRQ lines fire concurrently, the spinlock protects only the `edac_mc_handle_error()` call site, not wider register sampling windows.
- `dmc520_get_dram_ecc_error_info()` zeroes fields when valid bits are absent, so reports can look precise even though hardware did not provide usable coordinates.
- Probe and remove compute/clear interrupt masks dynamically from discovered IRQs; a platform with mismatched IRQ naming silently loses coverage.

## Test/build signals
- Built as a `module_platform_driver()` with OF match for `"arm,dmc-520"`.
- Successful runtime setup requires ECC enabled in hardware, at least one named IRQ present, and valid register mapping.
- The strongest validation signals are IRQ registration, MC sysfs population, and CE/UE counter increments under ECC injection or real faults.
