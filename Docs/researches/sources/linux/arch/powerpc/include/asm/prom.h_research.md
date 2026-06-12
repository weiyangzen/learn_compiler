# Research: sources/linux/arch/powerpc/include/asm/prom.h

## Purpose
Defines the PowerPC Open Firmware and PAPR-facing boot-device-tree format, selected OF parsing helpers, and the option-vector capability bits used during firmware architecture negotiation.

## Important APIs/data structures
The central structure is `struct boot_param_header`, which describes the flattened device tree block passed into the kernel or kexec image. Other important interfaces are `of_parse_dma_window()`, `of_instantiate_rtc()`, `of_get_ibm_chip_id()`, `struct of_drc_info`, `of_read_drc_info_cell()`, and the many `OV*` option-vector constants used for client-architecture-support negotiation.

## Control flow
Early boot code receives a `boot_param_header`, locates the structure, string, and reserved-memory blocks, and parses OF content from there. Later firmware negotiation and dynamic-reconfiguration code interpret the option vectors and DRC info cells to decide what platform capabilities, MMU modes, hotplug features, and affinity models are available.

## Dependencies
The header depends on Linux types, firmware feature handling, OF `device_node`/`property` consumers, and big-endian device-tree field interpretation. Much of its meaning comes from early boot and firmware code that lives outside this file.

## Integration points
It sits on the boundary between firmware and the kernel for boot-time device tree ingestion, CAS negotiation, DMA window parsing, and dynamic reconfiguration support. The OV5 definitions are also reused by `firmware_has_feature()` validation paths.

## Risks
The boot parameter structure is versioned and endian-sensitive, so incorrect field interpretation can corrupt the entire early boot view of hardware. The option-vector bits are also overloaded across negotiation and runtime feature validation, which raises the risk of using the wrong index or feature mask.

## Test/build signals
Build signals come from OF/PAPR-capable PowerPC kernels and kexec code compiling these declarations. Runtime confidence requires successful early boot on OF systems, correct DMA-window parsing, stable CAS negotiation, and correct interpretation of dynamic-reconfiguration metadata.
