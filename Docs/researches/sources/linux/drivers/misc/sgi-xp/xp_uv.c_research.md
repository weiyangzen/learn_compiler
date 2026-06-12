# Research: sources/linux/drivers/misc/sgi-xp/xp_uv.c

## Purpose

This file provides the UV-specific implementation of XP platform hooks. It converts virtual/global/socket physical addresses, performs remote memory copies through GRU services, maps CPUs to NASIDs, and changes UV BIOS memory protection.

## Important APIs/Data Structures

- `xp_pa_uv()` wraps `uv_gpa()` for virtual-to-global physical conversion.
- `xp_socket_pa_uv()` converts a global physical address to socket physical RAM using `uv_gpa_to_soc_phys_ram()`.
- `xp_remote_memcpy_uv()` copies remote memory with `gru_copy_gpa()` or delegates MMR reads to `xp_remote_mmr_read()`.
- `xp_cpu_to_nasid_uv()` maps CPUs through UV pnodes into NASIDs.
- `xp_expand_memprotect_uv()` and `xp_restrict_memprotect_uv()` call UV BIOS memory protection operations.
- `xp_init_uv()` populates the exported XP platform function pointers and partition metadata.

## Control Flow

XP initialization checks for a UV system, sets maximum partitions and local partition metadata, and installs UV function pointers. Remote memory copy first detects whether the source GPA is in MMR space; MMR reads must be eight bytes and are handled by `gru_read_gpa()`, while normal memory copies use `gru_copy_gpa()`. BIOS memory protection helpers translate BIOS failures into `xpBiosError`.

## Dependencies

The file depends on UV hub and BIOS headers, GRU kernel services from `../sgi-gru/grukservices.h`, and XP status definitions from `xp.h`. On x86 it uses `sn_partition_id` and `sn_region_size`.

## Integration Points

XPC partition discovery and reserved-page setup use `xp_pa`, `xp_socket_pa`, `xp_remote_memcpy`, and `xp_cpu_to_nasid` installed here. GRU services provide the actual cross-partition data movement. UV BIOS memory protection hooks support partition-safe access to shared XP/XPC structures.

## Risks

GRU read/copy failures are collapsed to `xpGruCopyError`, so callers lose detailed GRU substatus. MMR reads assert an eight-byte length and an MMR source, making misuse a BUG path. The code is UV-only and returns `xpUnsupported` if called on non-UV systems. BIOS memory protection paths are gated to x86_64; unsupported configurations are compile-time errors.

## Test/Build Signals

Build signals include available UV hub, BIOS, and GRU service symbols. Runtime signals include `xp_init_uv()` returning `xpSuccess` on UV, successful reserved-page remote copies in XPC discovery, GRU error logs on copy/read failures, and BIOS memory protection calls returning `BIOS_STATUS_SUCCESS`.
