# Research: sources/linux/drivers/infiniband/hw/hfi1/affinity.c

## Purpose

`affinity.c` manages CPU affinity decisions for HFI1 devices, interrupts, completion vectors, and user processes. It builds a global NUMA-aware affinity database, reserves CPUs for interrupt classes, maps completion vectors to CPUs, updates SDMA IRQ affinity after user changes, and recommends CPU placement for user contexts.

## Important APIs and Data Structures

- Global `node_affinity` stores all per-NUMA-node affinity entries plus process-affinity tracking.
- `hfi1_per_node_cntr` records how many HFI devices are present per NUMA node.
- `struct cpu_mask_set` tracks available CPUs in `mask`, currently used CPUs in `used`, and an overload generation counter.
- `struct hfi1_affinity_node` contains default interrupt, receive interrupt, general interrupt, and completion-vector CPU masks for one NUMA node.
- Public entry points include `node_affinity_init`, `node_affinity_destroy_all`, `hfi1_dev_affinity_init`, `hfi1_dev_affinity_clean_up`, `hfi1_get_irq_affinity`, `hfi1_put_irq_affinity`, `hfi1_comp_vectors_set_up`, `hfi1_comp_vectors_clean_up`, `hfi1_comp_vect_mappings_lookup`, `hfi1_get_proc_affinity`, and `hfi1_put_proc_affinity`.

## Control Flow

Initialization begins with `node_affinity_init`, which seeds process affinity with online CPUs, calculates sibling/node counts, initializes the non-hyperthread "real" CPU mask, allocates `hfi1_per_node_cntr`, and scans PCI IDs in `hfi1_pci_tbl` to count devices per NUMA node. Invalid PCI NUMA information falls back to one device per possible node and logs performance warnings.

`hfi1_dev_affinity_init` creates or finds the node entry for `dd->node`. For a new node, it partitions local real CPUs into general/control interrupt CPUs, receive interrupt CPUs, default interrupt CPUs, and completion-vector CPUs. It then reserves a per-device subset of completion-vector CPUs using per-CPU counters so multiple devices on a node divide CPUs fairly.

Completion-vector setup allocates `dd->comp_vect_mappings` and assigns each completion vector to an available CPU, preferring CPUs not used by SDMA/default interrupts. Cleanup releases those CPUs and frees the mapping array.

IRQ affinity uses `get_irq_affinity` under the global lock. SDMA and netdev contexts draw from default interrupt CPUs, non-control receive contexts draw from receive CPUs, and general/control contexts use the general interrupt CPU. SDMA IRQs also register an affinity notifier; if a user changes `/proc/irq` affinity, `hfi1_update_sdma_affinity` updates driver accounting.

Process affinity uses `hfi1_get_proc_affinity`. If the process already has a constrained affinity, it respects it. Otherwise it rotates through hardware-thread groups, prefers the device NUMA node, avoids CPUs used by interrupts when possible, falls back to interrupt CPUs, and then falls back to other NUMA nodes. `hfi1_put_proc_affinity` releases the CPU from the global process mask set.

## Dependencies

The file depends on Linux topology, cpumask, interrupt affinity notifier, NUMA, PCI discovery, mutexes, percpu storage, and HFI1 internal structures from `hfi.h`, `affinity.h`, `sdma.h`, and `trace.h`. It uses driver logging helpers such as `hfi1_cdbg`, `dd_dev_err`, `dd_dev_warn`, and `dd_dev_info`.

## Integration Points

Device initialization calls `node_affinity_init` globally and `hfi1_dev_affinity_init` per device. MSI-X setup calls `hfi1_get_irq_affinity` and teardown calls `hfi1_put_irq_affinity`. RDMA completion-vector lookup flows through `hfi1_comp_vect_mappings_lookup`. User context open/close paths can use `hfi1_get_proc_affinity` and `hfi1_put_proc_affinity` to guide CPU placement.

## Risks

- The global `node_affinity.lock` protects most shared structures; missing it around mask mutations can corrupt CPU accounting.
- CPU mask generation logic intentionally allows overload after all CPUs are used. Changes to `_cpu_mask_set_gen_inc` or `_cpu_mask_set_gen_dec` can cause starvation, premature reuse, or leaked reservations.
- `init_real_cpu_mask` assumes hyperthread siblings are not enumerated in succession except in a single-core case; unusual CPU topology can reduce affinity quality.
- `hfi1_update_sdma_affinity` checks `cpu > num_online_cpus()`, which is a weaker bound than `cpu >= nr_cpu_ids`; invalid sparse CPU IDs should be considered carefully before edits.
- Per-device completion-vector cleanup releases CPUs by maximum per-CPU counter rather than by stored device mask ordering, so counter consistency is important.
- PCI NUMA fallback hides invalid firmware topology by continuing with degraded placement.

## Test and Build Signals

- Build signal: this file requires topology and interrupt affinity notifier APIs and must compile under the HFI1 kbuild object list.
- Runtime logs under the AFFINITY and PROC debug categories show CPU set partitioning, IRQ-to-CPU mapping, completion-vector mapping, and process assignment.
- Test configurations should cover single CPU, SMT enabled, multiple NUMA nodes, multiple HFI devices per node, missing/invalid PCI NUMA node, and user-modified SDMA IRQ affinity.
- Teardown tests should verify that repeated setup/cleanup is leak-free for completion-vector mappings, IRQ hints, affinity notifiers, percpu counters, and global node entries.
