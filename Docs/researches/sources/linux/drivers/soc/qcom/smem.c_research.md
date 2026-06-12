# Research: sources/linux/drivers/soc/qcom/smem.c

## Purpose
`smem.c` implements the Qualcomm Shared Memory Manager. It maps global and private SMEM regions, validates firmware tables and partitions, allocates new SMEM items, resolves existing items to kernel pointers, reports free space, converts SMEM virtual addresses to physical addresses, and exports SoC ID/feature-code helpers.

## Important APIs/Data Structures
Firmware layouts include `struct smem_header`, `struct smem_global_entry`, `struct smem_ptable`, `struct smem_ptable_entry`, `struct smem_partition_header`, `struct smem_private_entry`, and `struct smem_info`. Runtime state is `struct qcom_smem`, which stores the hwspinlock, region list, partition table, global partition, per-host private partitions, item count, and registered socinfo platform device.

Exported APIs include `qcom_smem_alloc()`, `qcom_smem_get()`, `qcom_smem_get_free_space()`, `qcom_smem_virt_to_phys()`, `qcom_smem_get_soc_id()`, `qcom_smem_get_feature_code()`, `qcom_smem_is_available()`, and `qcom_smem_bust_hwspin_lock_by_host()`.

## Control Flow
Probe resolves the primary reserved memory or `"memory-region"` phandle, optionally resolves `"qcom,rpm-msg-ram"`, maps the header and partition-table windows, maps auxiliary regions, checks that SBL initialized SMEM, obtains the hwspinlock, reads heap size under lock, detects SMEM version, maps either a global partition or legacy global heap, enumerates private partitions involving the APPS host, publishes the singleton `__smem`, and registers a `qcom-socinfo` child device.

Allocation validates singleton availability, item range, and fixed-item restrictions, takes the hwspinlock, and chooses a host private partition, global partition, or legacy global heap. Private allocation appends an uncached entry and advances free offset after a write barrier. Global allocation updates TOC entry offset/size before marking allocated.

Lookup chooses the same partition hierarchy and scans uncached then cached private lists, or resolves a global TOC entry and auxiliary region.

## Dependencies
The file depends on reserved memory, OF address parsing, MMIO, hwspinlocks, platform devices, sizes/slab helpers, and QCOM SMEM/SOCINFO public headers. It is a core dependency for `smp2p.c`, `qcom_stats.c`, and many external Qualcomm drivers.

## Integration Points
Clients use exported SMEM APIs to share structured data with remote processors. `smp2p.c` allocates and retrieves SMP2P items through this API. `qcom_stats.c` reads subsystem sleep stats from SMEM. The socinfo child device is registered after SMEM is available.

## Risks
This code parses firmware-owned shared memory; corrupt magic, canaries, offsets, sizes, or host IDs must be rejected to prevent out-of-range access. Allocation correctness depends on hwspinlock acquisition and write barriers because remote processors may read without taking locks. The singleton `__smem` controls global availability and must not be used before probe. Version handling supports global heap v11 and global partition v12 only. Address conversion assumes pointers came from mapped SMEM regions.

## Test/Build Signals
The driver registers at `arch_initcall(qcom_smem_init)` for `"qcom,smem"`. Build coverage requires hwspinlock and reserved-memory support. Runtime signals are successful SMEM probe, no invalid partition/canary errors, available exported SMEM items, successful SMP2P/stat clients, and socinfo child registration. No in-file self-test exists.
