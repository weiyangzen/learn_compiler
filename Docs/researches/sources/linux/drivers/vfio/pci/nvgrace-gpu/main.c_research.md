# Research: sources/linux/drivers/vfio/pci/nvgrace-gpu/main.c

## Purpose
This file implements a VFIO PCI driver for NVIDIA Grace Hopper/Blackwell GPUs with CPU-coherent device memory. It can expose host-described GPU memory as fake VFIO BARs, emulate their config-space BAR registers, support mmap/read/write paths, and fall back to generic VFIO PCI behavior when memory properties are absent.

## Important APIs/Data Structures
- `struct mem_region` records physical base, actual memory length, rounded BAR size, emulated BAR value, kernel mapping, and PFN address-space registration.
- `struct nvgrace_gpu_pci_core_device` extends `vfio_pci_core_device` with `usemem`, optional `resmem`, remap locking, MIG hardware-bug state, and reset readiness state.
- Two VFIO op tables exist: `nvgrace_gpu_pci_ops` for fake device-memory BARs and `nvgrace_gpu_pci_core_ops` for generic fallback.
- `nvgrace_get_dmabuf_phys()` maps fake BAR regions into DMA-buf physical-vector export.

## Control Flow
Probe first polls BAR0 readiness, then tries to read ACPI/device properties `nvidia,gpu-mem-base-pa` and `nvidia,gpu-mem-size`. If present, it partitions memory into cacheable `usemem` and, on affected Grace Hopper hardware, non-cacheable `resmem`, then registers the enhanced VFIO ops. Open enables VFIO PCI, sets up BAR0 mapping, registers PFN address spaces for memory failure reverse lookup, and initializes fake BAR state. Mmap routes fake BAR offsets to PFNMAP VMAs; faults insert PFNs only after reset-readiness checks. Read/write paths map device memory with `memremap()` or `ioremap_wc()` on demand, clip accesses to rounded BAR sizes, and fill reads beyond actual memory with `0xff`. Config read/write emulates 64-bit BAR2/BAR4 register pairs.

## Dependencies
The file depends on VFIO PCI core, runtime PM, PCI P2PDMA, memory-failure PFN address spaces, ACPI/device properties, BAR0 MMIO polling, and architecture support for cached/non-cached mappings.

## Integration Points
The driver matches specific NVIDIA GH/GB device IDs through driver override. It integrates with VFIO region info, mmap, read/write, reset_done AER callback, and DMA-buf physical export. The generic VFIO PCI core remains the fallback path for normal PCI regions.

## Risks
The fake BAR ABI depends on rounded power-of-two BAR sizes while actual memory may be shorter. Reset readiness checks must serialize first post-reset access to avoid corrected RAS events. The resmem split is a hardware workaround and must track DVSEC capability accurately. Read/write mappings are lazy and protected by `remap_lock`; teardown must unmap both mapping types correctly.

## Test/Build Signals
Build signals include arm64 or 64-bit compile-test success with `VFIO_PCI_CORE`. Runtime signals include successful BAR0 readiness polling, property parsing, correct sparse mmap region info, successful PFN fault insertion, proper fake BAR config emulation, reset_done readiness polling, and clean fallback when memory properties are missing.
