# Research: sources/linux/drivers/edac/imh_base.c

## Purpose
`imh_base.c` is an EDAC driver for Intel servers using the IMH-based integrated memory/IO hub design, currently keyed to Diamond Rapids configuration data. It discovers per-package memory-controller MMIO bases through local-package register reads, builds `skx_common` memory-controller objects, checks DIMM population and ECC enablement, and attaches the generic Sapphire Rapids/Skylake-X style MCE decode path from `skx_common`.

## Important APIs/data structures
- `struct local_reg`: describes a register that must be read from a CPU in the target package's local MMIO view.
- `struct res_config dmr_cfg`: platform-specific register layout and IP base/size description for Diamond Rapids memory resources.
- `read_local_reg()`: maps an MMIO region, dispatches a function on a CPU in the target package, and reads the local-view register there.
- `imh_get_all_mmio_base_h()`: discovers north/south IMH MMIO bases for every package and allocates `struct skx_dev` objects.
- `imh_get_munits()`: populates per-package `skx_imc` objects and numbering.
- `imh_get_dimm_config()`: reads DIMM configuration registers via `skx_common` helpers and validates ECC enablement per populated channel.
- `imh_register_mci()`: delegates final EDAC registration to `skx_register_mci()`.

## Control flow
Module init first rejects GHES ownership, other EDAC owners, and hypervisors, then matches the current CPU against `imh_cpuids`. The selected `res_config` is handed to the shared `skx_common` layer with `skx_set_res_cfg()`.

The driver then reads TOLM and TOHM using local-package register access, updates `skx_common` address bounds, and derives the number of DDR memory controllers by examining PCU bitmaps. `imh_get_all_mmio_base_h()` allocates one `skx_dev` per package, discovers north and optional south high MMIO bases, initializes the MC mapping table, and links the device into the shared EDAC list.

Next, `imh_get_munits()` walks the package list, discovers actual DDR IMC instances using `get_imc_bitmap()`, maps each controller MMIO window, creates an associated synthetic `device`, sets logical-to-physical MC mapping, and assigns socket IDs. The driver also checks whether 2-level memory mode is enabled through home-agent mode registers and tells `skx_common` about it.

Finally `imh_register_mci()` calls `skx_register_mci()` for each active IMC, `skx_adxl_get()` acquires extra decode resources, and the driver registers `skx_mce_check_error` on the MCE decode chain. Teardown reverses those `skx_common` integrations and unregisters the notifier.

## Dependencies
- Heavy reliance on `skx_common.h` / `skx_common` helper APIs for MC mapping, DIMM info extraction, MCE decode, ADXL support, debugfs, and teardown.
- x86 CPU/package topology for selecting a CPU inside each package.
- MMIO mapping and synchronous cross-CPU function calls.
- EDAC core for final controller registration.

## Integration points
- Uses the x86 CPU ID table rather than PCI or platform buses for device matching.
- Delegates most EDAC registration and runtime error decoding to the shared `skx_common` infrastructure.
- Registers an MCE notifier block pointing at `skx_mce_check_error`.
- Shares the EDAC list and memory-configuration state with the wider Intel server EDAC framework.

## Risks
- Package-local register reads depend on finding an online CPU in each package; partial CPU hotplug states could make enumeration fail.
- Memory-controller counts are derived dynamically from capability bitmaps and then written back into `res_config`, so later code depends on that mutable configuration staying coherent.
- There are several allocation and mapping steps inside package discovery; partial failures require `skx_remove()` to clean up correctly.
- Since runtime error handling lives mostly in `skx_common`, mismatches between this file's topology setup and `skx_common` expectations can cause subtle decode errors.

## Test/build signals
- Build signals: x86-only, depends on `skx_common`, CPU topology support, and EDAC.
- Probe-time signals: debug output shows MMIO bases, MC bitmaps, TOLM/TOHM, socket IDs, and 2LM detection.
- Runtime signals: actual memory errors are handled through the shared `skx_mce_check_error` path rather than custom code here.
- Good regressions include package discovery on multi-socket systems, sparse north/south IMC population, and DIMM/ECC validation through `imh_get_dimm_config()`.
