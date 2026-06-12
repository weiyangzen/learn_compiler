# Research: sources/linux/arch/s390/boot/ipl_report.c

## Purpose
This file handles secure IPL report data during boot. It discovers certificate and component report blocks exposed through the IPL parameter structures, reserves the original report memory so allocators do not overwrite it, and later copies compact bootdata versions into allocator-owned memory for the decompressed kernel to consume.

## Important APIs/Data Structures
Important globals are ipl_secure_flag, ipl_cert_list_addr, ipl_cert_list_size, early_ipl_comp_list_addr, and early_ipl_comp_list_size. Exported functions are read_ipl_report, save_ipl_cert_comp_list, and ipl_report_certs_intersects. Internal state is anchored by the certs and comps pointers and the ipl_report_needs_saving flag.

## Control Flow
read_ipl_report first checks whether the stored IPL block advertises an IPL report, then walks from the lowcore IPL parameter block pointer through the parameter list into the report list, scanning report blocks until it finds both certificates and components. If both exist, it marks the report for saving and reserves the underlying memory range. Later save_ipl_cert_comp_list computes compact output sizes, allocates permanent boot memory, copies component entries verbatim and certificate payloads as length-prefixed blobs, then releases the original reserved IPL report area.

## Dependencies
It depends on asm IPL uapi structures, lowcore access, the physmem reservation/allocation API, the generic intersects helper from boot.h, and on store_ipl_parmblock having already populated ipl_block and ipl_block_valid.

## Integration Points
startup_kernel calls read_ipl_report before memory detection and save_ipl_cert_comp_list after the physmem allocator is ready. physmem_info.c consults ipl_report_certs_intersects to avoid allocating on top of certificate payloads while the original report memory is still temporarily reserved.

## Risks
The parser trusts intricate firmware-provided length fields and block chaining, so malformed data could make the boot path ignore secure IPL or reserve the wrong memory span. The temporary two-phase lifetime is also delicate: forgetting to reserve or free at the right time would either corrupt the report or leak early memory.

## Test/Build Signals
There are no direct tests, but successful secure IPL propagation requires both component and certificate lists to be present and copied. Good runtime signals are nonzero saved list sizes, correct reservation behavior during early allocation, and the decompressed kernel later recognizing secure-IPL state.
