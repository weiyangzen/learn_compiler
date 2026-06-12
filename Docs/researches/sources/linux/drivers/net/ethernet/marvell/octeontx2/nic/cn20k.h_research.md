# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.h

## Purpose

This header declares the CN20K-specific NIC entry points used by probe, mailbox, and TC offload code. It is a compact interface for switching a NIC instance to CN20K hardware operations and for using CN20K mailbox interrupt and MCAM priority-management helpers.

## Important APIs/Data Structures

- Forward declarations for `struct otx2_flow_config` and `struct otx2_tc_flow` avoid including heavier TC internals in the header.
- `cn20k_init()` assigns the CN20K `dev_hw_ops` table.
- PF/VF mailbox interrupt APIs register, enable, and disable CN20K PF-side VF mailbox IRQs.
- TC APIs update MCAM table state on add/delete, allocate priority-aware MCAM entries, and free entries.

## Control Flow

The header has no standalone runtime control flow. It exposes functions implemented in `cn20k.c`. Probe or hardware-detection code calls `cn20k_init()`, SR-IOV/mailbox setup calls the interrupt helpers, and TC flow setup/delete paths call the MCAM helper functions.

## Dependencies

- Includes `otx2_common.h` for `struct otx2_nic` and common NIC definitions.
- Function signatures depend on TC flower types such as `struct flow_cls_offload`, NPC mailbox request structures, and driver flow-list types.
- Depends on `cn20k.c` being linked into the PF driver, which the NIC Makefile does unconditionally for the PF object.

## Integration Points

- Hardware operation selection integrates through `cn20k_init()`.
- SR-IOV mailbox setup integrates through the register/enable/disable interrupt helpers.
- TC offload integrates through CN20K-specific MCAM allocation and compaction routines.
- Shared NIC code can include this header without knowing CN20K implementation details.

## Risks

- The header exposes TC internals enough that type changes in TC flow structures require synchronized prototype updates.
- There are no CONFIG stubs because CN20K support is part of the core PF build; moving it behind a Kconfig symbol would require fallback definitions.
- Callers must use these functions only on CN20K hardware, since register layouts and MCAM priority behavior are generation-specific.

## Test/Build Signals

- Build signal: PF driver links with `cn20k.c` and all prototypes match their definitions.
- Runtime signal: CN20K hardware selects CN20K ops and TC/mailbox helper calls succeed.
- Failure signal: unresolved CN20K symbols, wrong IRQ handlers on CN20K, or TC helper use on older hardware indicate integration mistakes.
