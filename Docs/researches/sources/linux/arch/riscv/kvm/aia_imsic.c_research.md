# Research: sources/linux/arch/riscv/kvm/aia_imsic.c

## Purpose
Implements the guest IMSIC backend for RISC-V KVM AIA, including software register files, hardware VS-file assignment, migration between CPUs, MMIO injection, and attribute access.

## Important APIs/Data Structures
- `struct imsic_mrif_eix`, `struct imsic_mrif`: software model of EIP/EIE banks plus `eithreshold` and `eidelivery`.
- `struct imsic`: per-VCPU IMSIC state with MMIO device, software file, VS-file ownership, and locks.
- Low-level helpers: `imsic_eix_read/swap/write/set()`, `imsic_mrif_rmw()`, and `imsic_mrif_topei()`.
- State-migration helpers: `imsic_vsfile_read()`, `imsic_swfile_read()`, `imsic_swfile_update()`, `kvm_riscv_vcpu_aia_imsic_release()`, `update()`.
- Public entry points: init/cleanup/reset/inject, `rw_attr`, `has_attr`, and interrupt presence checks.

## Control Flow
- The backend maintains one of two authoritative states at a time: hardware VS-file on a host CPU or software MRIF memory.
- Guest migration or entry calls `kvm_riscv_vcpu_aia_imsic_update()`, which allocates a new HGEI/VS-file, remaps the guest IMSIC GPA to that hardware page, copies state from the old VS-file or SW-file, and updates `HSTATUS.VGEIN`.
- When hardware resources are unavailable or mode is emulation/auto fallback, state remains in the software MRIF and external interrupt injection is reflected through `IRQ_VS_EXT`.
- Guest/user access to IMSIC registers routes either to the software MRIF or to the hardware VS-file through remote-on-CPU helper calls.

## Dependencies
- Depends on AIA global helpers for HGEI allocation and MSI limits.
- Calls MMU ioremap/iounmap helpers from `mmu.c` to redirect the guest IMSIC GPA toward the chosen VS-file.
- Uses KVM MMIO bus infrastructure and raw CSR manipulation.

## Integration Points
- Core AIA code uses this backend for per-VCPU interrupt file assignment and CSR-backed interrupt delivery.
- `aia_device.c` delegates per-VCPU IMSIC init/cleanup and attribute operations here.
- MMIO writes to guest IMSIC pages are converted into MSI injection, while CSR emulation uses the MRIF/VS-file register helpers.

## Risks
- This is one of the most concurrency-heavy files in the subset: it mixes rwlocks, raw spinlocks, per-CPU ownership, remote CPU execution, and guest MMIO remapping.
- VS-file migration has multiple redirection phases; ordering bugs can lose interrupts or duplicate state.
- 32-bit and 64-bit paths differ for EIP/EIE bank access, increasing maintenance cost.

## Test/Build Signals
- Initialization explicitly fails on allocation or MMIO registration errors.
- Runtime signals include correct VCPU migration behavior, successful `KVM_EXIT_FAIL_ENTRY_NO_VSFILE` handling in HW-accelerated mode, and guest-observable interrupt delivery through both MMIO and CSR paths.
