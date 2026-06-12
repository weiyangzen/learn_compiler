# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_mr.c

## Purpose
This file implements MTHCA memory region and memory translation table management. It allocates MPT keys, manages MTT segment space with a buddy allocator, writes physical page lists into firmware-visible MTTs, and transitions MPT entries between software and hardware ownership.

## Important APIs and Data Structures
`struct mthca_mtt` records a buddy allocator, order, and first segment. `struct mthca_mpt_entry` is the packed firmware memory protection table entry. Public APIs include `mthca_alloc_mtt()`, `mthca_free_mtt()`, `mthca_write_mtt()`, `mthca_mr_alloc()`, `mthca_mr_alloc_notrans()`, `mthca_mr_alloc_phys()`, `mthca_free_mr()`, and MR table init/cleanup.

## Control Flow
MTT allocation rounds requested entries to a power-of-two order, reserves a segment range, and maps corresponding mem-free table chunks if needed. MTT writes use `WRITE_MTT` mailboxes for the general path, direct PCI/ICM writes for FMR-enabled paths, and device-specific key swizzling for Tavor vs Arbel. MR allocation gets an MPT index, derives lkey/rkey, optionally gets an MPT table chunk, fills an MPT mailbox with PD, access flags, IOVA, length, and MTT base, then calls `mthca_SW2HW_MPT()`. Freeing calls `mthca_HW2SW_MPT()`, returns the MPT key, and frees MTTs.

## Dependencies
The file depends on `mthca_cmd.h` firmware commands, `mthca_memfree.h` table helpers, `mthca_provider.h` MR fields, PCI BAR mapping for Tavor FMR, Linux bitmaps/spinlocks, and endian conversions.

## Integration Points
Provider DMA MR and user MR registration call into this file after gathering user DMA blocks. PD allocation creates a privileged no-translation MR. QP, CQ, SRQ, and EQ buffers use registered MRs through buffer helpers outside this file.

## Risks
Key conversion differs by device generation and Sinai optimization flags; mismatches break lkey/rkey lookup. MTT direct writes require page-boundary and segment-alignment invariants. Buddy allocator imbalance can permanently lose translation space. Error unwinds must release table chunks, keys, and ioremaps in the correct order.

## Test and Build Signals
Compile with MTHCA and FMR-related paths. Runtime signals include successful user MR registration/deregistration, DMA MR creation, physical MR registration, and stress loops that validate no MTT/MPT leaks or `SW2HW_MPT`/`HW2SW_MPT` warnings.
