# Research: sources/linux/drivers/misc/sgi-gru/grufile.c

## Purpose
Implements the `/dev/gru` misc device, GRU mmap/ioctl interface, driver initialization, chiplet table setup, and TLB interrupt registration.

## Important APIs/Data Structures
Global state includes `gru_base`, `gru_start_paddr`, `gru_start_vaddr`, `gru_end_paddr`, `gru_max_gids`, and `gru_stats`. File operations include `gru_file_mmap()` and `gru_file_unlocked_ioctl()`. VMA operations are `gru_vma_close()` and `gru_fault` through `gru_vm_ops`.

## Control Flow
Initialization checks UV platform support, reads the GRU overlay physical base, registers `/dev/gru`, initializes proc support, allocates per-blade/chiplet tables, sets up UV TLB IRQs, and starts kernel services. Mmap requires shared writable, GSEG-aligned ranges and installs special VM flags plus VMA-private tracking. Ioctls dispatch context creation/options, exception detail, unload, TLB flush, call-OS, statistics, tests, config info, and chiplet dumps. Exit tears down IRQs/services/tables/device/proc and synchronizes MMU notifiers.

## Dependencies
Depends on UV architecture APIs, misc devices, VM operations, IRQ setup, proc init, GRU table/service functions outside this subset, and fault/dump helpers from listed files.

## Integration Points
Connects userspace to the GRU subsystem. It calls fault handlers in `grufault.c`, dump support in `grukdump.c`, and handle/table helpers through headers. IRQs installed here enter `gru0_intr()`, `gru1_intr()`, or `gru_intr_mblade()`.

## Risks
The driver only supports pre-UV3 UV systems; unsupported systems return success without registering hardware. Resource cleanup must mirror multi-stage init. GSEG mmap requires strict alignment and flags, and VMA close must unload contexts and drop references correctly.

## Test/Build Signals
Build should succeed for x86_64 UV-capable configs. Runtime signals include `/dev/gru` registration, printed GRU address range, successful mmap/context creation, IRQ setup per blade/chiplet, and clean module exit.
