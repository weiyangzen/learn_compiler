# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_main.c

## Purpose
This file is the mthca PCI/module entry point. It validates module profiles, probes supported HCAs, initializes firmware and resources for Tavor or memfree Arbel/Sinai modes, registers the RDMA device, handles removal/restart, and wires module init/exit.

## Important APIs/Data Structures
- Module parameters control debug logging, MSI-X use, PCI tuning, resource profile sizes, FMR reserved MTTs, and MTTs per segment.
- `hca_profile` supplies default resource counts for QPs, CQs, MCGs, MPTs, MTTs, UDAVs, and UARC size.
- `mthca_hca_table[]` maps PCI driver data to minimum/current firmware versions and mode flags.
- `__mthca_init_one()` and `__mthca_remove_one()` implement probe/remove internals.
- `mthca_init_tavor()`, `mthca_init_arbel()`, `mthca_init_icm()`, `mthca_setup_hca()`, and `mthca_close_hca()` stage hardware-specific bring-up and teardown.
- `__mthca_restart_one()` supports catastrophic-error reset recovery.

## Control Flow
Module init validates profile parameters, initializes catastrophic-error support, and registers the PCI driver. Probe enables PCI, validates BARs, requests regions, sets DMA capabilities, allocates `mthca_dev`, resets hardware, initializes the command interface, tunes PCI if requested, initializes firmware/HCA mode, optionally enables MSI-X, sets up driver resources and event-driven commands, registers the RDMA device, creates MAD agents, and marks the device active. Error paths unwind each completed stage in reverse. Remove unregisters agents/device, closes ports, tears down resource tables, returns commands to polling, closes firmware/HCA state, frees IRQ vectors, and disables PCI.

## Dependencies
- Includes Linux module/init/PCI/interrupt/GFP APIs.
- Depends on command, profile, memfree, reset, WQE, provider, catas, EQ/CQ/QP/MR/PD/UAR/AV/MCG/SRQ, and MAD internals.
- Uses PCI device IDs for Tavor, Arbel, and Sinai variants.

## Integration Points
- Owns the lifetime of `struct mthca_dev` and every subtable declared in `mthca_dev.h`.
- Calls into `mthca_cmd.c` for all firmware state transitions.
- Calls `mthca_init_eq_table()` before enabling event-driven commands, then validates command interrupts with `mthca_NOP()`.
- Registers the provider device and MAD agents after all low-level resources are available.

## Risks
- Probe error unwinding is long and hardware-mode dependent; missing one cleanup step leaks MMIO, ICM, DMA, IRQ, or RDMA resources.
- MSI-X enablement is optimistic and falls back if the command interrupt test fails.
- Profile parameters are rounded to powers of two, so user-supplied values may change at module load.
- The source snapshot contains some duplicated statements; successful compilation should be verified for the exact tree.

## Test/Build Signals
- Build signal is `ib_mthca.o` linking as the PCI driver entry point.
- Runtime signals include successful probe logs, firmware version warning when applicable, passing `NOP` IRQ test, RDMA device registration, MAD agent creation, clean remove, and successful restart after catastrophic errors.
