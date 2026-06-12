# Research: sources/linux/arch/powerpc/kernel/nvram_64.c

## Purpose
Implements PPC64 NVRAM partition discovery and management, OS-owned NVRAM log partitions, and persistent crash-log storage through either pstore or direct `kmsg_dump` fallback. It is the architecture glue that turns firmware-backed nonvolatile storage into persistent RTAS/oops/panic logs.

## Important APIs/Data Structures
Important structures are `struct nvram_header`, `struct nvram_partition`, and `struct nvram_os_partition`, along with global partition descriptors such as `rtas_log_partition`, `oops_log_partition`, `skiboot_partition`, `of_config_partition`, and `common_partition`. Key APIs include `nvram_scan_partitions`, `nvram_find_partition`, `nvram_create_partition`, `nvram_remove_partition`, `nvram_init_os_partition`, `nvram_write_os_partition`, `nvram_read_partition`, and `nvram_init_oops_partition`. On the logging side, `nvram_pstore_open/read/write`, `oops_to_nvram`, and `zip_oops` drive persistence.

## Control Flow
Startup begins by scanning raw NVRAM headers into a linked-list partition map. OS partitions are then found or created with `nvram_init_os_partition`, possibly reclaiming obsolete OS partitions if space is tight. `nvram_init_oops_partition` allocates buffers, prefers pstore registration when possible, and otherwise registers a `kmsg_dumper`. At crash time `oops_to_nvram` captures printk data, attempts compression, and writes a typed record to the oops partition; pstore mode follows the same underlying partition write path through `nvram_pstore_write`. Readback iterates configured record types in `nvram_pstore_read`, resolves the correct partition, decodes the oops header format, and returns buffers to the pstore consumer.

## Dependencies
Depends on platform NVRAM callbacks in `ppc_md`, firmware partition conventions, RTAS/PowerNV distinctions, pstore, `kmsg_dump`, zlib, OF helpers, and memory allocation. The partition allocator assumes 16-byte NVRAM blocks and uses a linked-list model over raw firmware storage.

## Integration Points
This file bridges firmware-provided NVRAM with Linux persistent logging. It integrates with platform NVRAM read/write methods, pstore core registration, panic/oops logging through `kmsg_dump`, RTAS event coexistence checks, and user-facing NVRAM-backed crash data consumers.

## Risks
Persistent storage is small and shared, so the code has to recycle partitions and may fall back to smaller-than-requested regions. Corrupt partition headers or checksums stop the scan early and can hide later partitions. The crash path also runs under stressed conditions, so allocation failures or compression failures are expected and need graceful fallback, but still reduce retained diagnostic data.

## Test/Build Signals
Build signals include `CONFIG_PSTORE`, platform-specific pSeries or PowerNV support, and availability of NVRAM hooks in `ppc_md`. Runtime confirmation includes successful partition scans, creation of `lnx,oops-log`, readable pstore records after reboot, or kmsg-dumper writes to NVRAM when pstore registration is unavailable. Failures show up as partition-creation errors, checksum warnings during scan, or missing persistent crash logs after a panic.
