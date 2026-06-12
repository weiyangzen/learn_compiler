# Research: sources/linux/mm/numa_emulation.c

## Purpose

`sources/linux/mm/numa_emulation.c` implements `numa=fake` support: it rewrites a discovered physical NUMA topology into an emulated node layout for testing, debugging, and policy experiments. It can split memory by requested node count, by fixed node size, or uniformly inside each physical node, then rebuilds CPU-to-node and distance mappings to match the fake topology.

## Important APIs and Data Structures

- `int emu_nid_to_phys[MAX_NUMNODES]`: maps each emulated node id back to the physical node that backs it.
- `numa_emu_cmdline(char *str)`: records the `numa=fake` command-line payload for later boot processing.
- `numa_emulation(struct numa_meminfo *numa_meminfo, int numa_dist_cnt)`: top-level transformer for parsed NUMA memory information.
- `split_nodes_interleave()`: splits physical memory into a requested number of fake nodes interleaved across physical nodes.
- `split_nodes_size_interleave()` and `split_nodes_size_interleave_uniform()`: split by fixed sizes or uniform per-physical-node count.
- `emu_setup_memblk()`: appends an emulated memblock and advances/removes the consumed physical memblock.
- `numa_add_cpu()` / `numa_remove_cpu()`: update node cpumasks so CPUs appear in all fake nodes mapped to the same physical node.

## Control Flow

Boot code stores the fake NUMA command string with `numa_emu_cmdline()`. `numa_memblks_init()` later calls `numa_emulation()` after real NUMA ranges are parsed and cleaned. If no command line exists, `numa_emulation()` restores identity `emu_nid_to_phys[]` and returns.

For active emulation, the function copies the physical `numa_meminfo` into `pi`, clears an emulated `ei`, initializes `emu_nid_to_phys[]` to `NUMA_NO_NODE`, and chooses a split mode. A command containing `U` requests uniform splitting of each physical node into `n` fake nodes. A command containing `M` or `G` is parsed as a size with `memparse()` and split into chunks of at least that size. A numeric command without size suffix splits total memory into `n` fake nodes. Split helpers account for absent memory holes, minimum fake-node size, DMA32 boundary preservation, and physical-node exhaustion.

After split construction, `numa_cleanup_meminfo(&ei)` validates the generated map. The code optionally copies the original distance table, computes the highest fake nid and default physical nid, rebuilds `numa_nodes_parsed`, calls `fix_pxm_node_maps()`, commits `ei` over the caller's `numa_meminfo`, updates CPU-to-node mappings, fills unmapped fake nodes with a default physical nid, resets and repopulates the NUMA distance table, and frees the copied physical distance table. On any failure it falls back to the original physical node mask and identity emulation mapping.

## Dependencies

This file depends on memblock-era NUMA parsing data from `numa_memblks.c`, topology and ACPI NUMA helpers, architecture hooks from `asm/numa.h`, `numa_emu_dma_end()`, `numa_emu_update_cpu_to_node()`, `fix_pxm_node_maps()`, `node_distance()`, and absent-page accounting through `absent_pages_in_range()`. CPU mask updates depend on `node_to_cpumask_map` or debug cpumask helpers depending on `CONFIG_DEBUG_PER_CPU_MAPS`.

## Integration Points

The main integration point is `numa_memblks_init()`, which hands the parsed physical memblock map to `numa_emulation()` before registering memblock nodes. The transformed `numa_meminfo`, `numa_nodes_parsed`, distance table, PXM maps, APIC/CPU node mapping, and `emu_nid_to_phys[]` then drive the rest of early NUMA initialization. Later CPU hotplug paths call `numa_add_cpu()` and `numa_remove_cpu()` so cpumasks reflect fake-node membership.

## Risks

The code mutates early boot topology state, so partial failure handling is critical. Risks include too many emulated memblocks, fake node sizes below `FAKE_NODE_MIN_SIZE`, memory holes causing undersized nodes, distance-table allocation failure, and PXM map collision when fake nodes overlap firmware identifiers. The distance override parser consumes optional colon-separated distances while filling an `N x N` matrix; malformed or short input falls back to physical distances but still depends on correct command pointer advancement. CPU cpumask updates assume `emu_nid_to_phys[]` is valid before CPU online operations.

## Test and Build Signals

Useful runtime signals are boot logs beginning with `Faking node`, warnings about too-small fake node sizes, disabled emulation warnings, and final NUMA distance output from architecture NUMA setup. Build coverage should include `CONFIG_NUMA`, ACPI NUMA-capable builds, and both debug and non-debug per-CPU map configurations. Practical tests boot with `numa=fake=N`, `numa=fake=<size>M`, `numa=fake=<size>G`, and `numa=fake=<n>U`, then verify `/sys/devices/system/node`, CPU masks, memory ranges, and node distances.
