# Research: sources/linux/arch/powerpc/kernel/prom_init.c

## Purpose
`prom_init.c` is the PowerPC early-boot bridge between the kernel image and Open Firmware. It runs before normal kernel virtual mapping is established, queries firmware, applies platform-specific policy, builds the flattened device tree, quiesces firmware, and finally jumps into `__start()`.

## Important APIs/Data Structures
- `prom_init(r3, r4, pp, r6, r7, kbase)`: top-level entry that sequences all early boot work.
- `call_prom()` / `call_prom_ret()`: generic firmware client-service wrappers around `enter_prom()`.
- `struct prom_t`: cached handles for `/`, `/chosen`, stdout, MMU, and memory services.
- `struct mem_map_entry mem_reserve_map[]`: reserve-map entries copied into boot params.
- `struct ibm_arch_vec` and option-vector substructures: pSeries capability advertisement payload passed to firmware.
- Allocation helpers `alloc_up()`, `alloc_down()`, `reserve_mem()`, `make_room()`: local boot-time allocator for RTAS, device tree, TCE tables, and related buffers.
- Device-tree builders `scan_dt_build_strings()`, `scan_dt_build_struct()`, `flatten_device_tree()`.

## Control Flow
- `prom_init()` relocates GOT state on PPC32, clears `.bss.prominit`, initializes firmware handles, and finds stdout.
- It parses boot arguments in `early_cmdline_parse()`, extracting options such as `mem=`, `iommu=`, `disable_radix`, `xive=off`, and `svm=`.
- On pSeries it calls `prom_send_capabilities()`, which populates `ibm_architecture_vec`, checks firmware platform-support bytes, computes a core count with `prom_count_smt_threads()`, and invokes `ibm,client-architecture-support`.
- `prom_init_mem()` scans `memory` nodes, derives `ram_top`, `rmo_top`, allocator limits, and honors `prom_memory_limit`.
- Platform follow-up includes `prom_find_boot_cpu()`, display setup, optional `prom_initialize_tce_table()`, `prom_instantiate_rtas()`, optional `prom_instantiate_sml()`, and `prom_hold_cpus()`.
- It writes `/chosen` properties for memory-limit, iommu policy, initrd, TCE range, and stdout metadata, applies platform fixups with `fixup_device_tree_*()`, and builds a new FDT via `flatten_device_tree()`.
- The file closes stdin when appropriate, calls firmware `quiesce`, optionally enters secure mode via `setup_secure_guest()`, and transfers control to `__start(hdr, kbase, ...)`.

## Dependencies
- Heavy dependence on Open Firmware services such as `finddevice`, `getprop`, `nextprop`, `open`, `close`, `call-method`, `start-cpu`, `package-to-path`, `instance-to-package`, and `quiesce`.
- Uses exported kernel/arch symbols visible in the whitelist script, including `__start`, `copy_and_flush`, `relocate`, `reloc_got2`, `linux_banner`, and low-memory secondary CPU stubs.
- Depends on PowerPC platform configuration gates such as `CONFIG_PPC64`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_SVM`, `CONFIG_PPC_CHRP`, `CONFIG_PPC_PMAC`, `CONFIG_PPC_EFIKA`, and endianness.

## Integration Points
- Produces the flattened device tree passed to the normal kernel entry path.
- Publishes Linux-specific firmware properties under `/chosen`, `/rtas`, display nodes, PCI host bridges, and selected platform nodes.
- Supplies RTAS base/entry information and optional SML handoff metadata for later runtime subsystems.
- Coordinates SMP bring-up by moving non-boot CPUs into the kernel’s low-memory holding pattern.
- Secure-guest mode integrates with Ultravisor entry through `enter_secure_mode()` and RTAS `ibm,os-term`.

## Risks
- This code runs before normal kernel services are available; allocator mistakes, reservation-map overflow, or bad firmware assumptions can make the machine unbootable.
- Device-tree fixups are platform-specific and brittle; incorrect path matches or property rewrites can silently break drivers.
- Capability negotiation can force incompatible MMU or interrupt modes if command-line policy and firmware support are misread.
- RTAS/TCE/SML allocation is tightly coupled to early memory layout; wrong limits can corrupt later boot allocations.
- Secure-mode flow relocates the kernel twice around the ultravisor call, making relocation correctness critical.

## Test/Build Signals
- The file explicitly avoids FORTIFY with `__NO_FORTIFY` to prevent extra symbol references in early boot.
- Many paths are compile-time gated by config options and architecture width/endian checks.
- `prom_init_check.sh` enforces a strict undefined-symbol whitelist and requires `.data`, `.bss`, and `.init.data` to stay empty in `prom_init.o`.
- Debug logging via `DEBUG_PROM` exists, but normal validation is mainly “boots successfully to `__start()` with a correct FDT and reserved-memory map”.
