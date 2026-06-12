# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed.h

## Purpose
- Provides the central private QED core driver definitions shared across QED source files: device/hardware-function state, resource identifiers, feature flags, tunneling configuration, queue manager state, DMAE state, debug/recovery state, helper macros, register accessors, and internal prototypes.
- Acts as the main integration header between hardware initialization, management firmware, protocol offloads, interrupt handling, resource allocation, and Linux PCI/netdevice glue.

## Important APIs/Data Structures
- Version and helper macros include `STORM_FW_VERSION`, `QED_MFW_GET_FIELD`, `QED_MFW_SET_FIELD`, `qed_db_addr()`, `qed_db_addr_vf()`, `ALIGNED_TYPE_SIZE`, `for_each_hwfn`, and `D_TRINE`.
- Enumerations define coalescing mode, NVM commands, tunnel modes/classes, PCI personalities, resources, features, device capabilities, WoL support, doorbell recovery execution modes, MF mode bits, UFP mode/priority, BAR IDs, HSI definition IDs, and slowpath work flags.
- `struct qed_hw_info` records personality, resource starts/counts, feature counts, traffic class state, function IDs, MAC/WWN data, mode/capability bits, MTU, and WoL support.
- `struct qed_hwfn` represents a hardware function and owns register views, doorbells, PTTs, SPQ/EQ/ConSQ, slowpath tasklet/work, protocol-specific substructures, context manager, interrupt state, MCP/DCBX/QM/DMAE/debug/doorbell recovery state, and optional SR-IOV work.
- `struct qed_dev` represents the whole PCI device, including chip identity, port/function topology, BAR mappings, hardware functions, interrupt params, protocol callbacks, LL2/debug/firmware/recovery fields, RDMA limits, and CMT affinity.
- Accessor/prototype section exposes resource macros, `qed_concrete_to_sw_fid()`, queue index helpers, doorbell recovery, register I/O macros (`REG_RD`, `REG_WR`, `DOORBELL`), device info, link update, decompression, recovery, slowpath IRQ, MFW TLV, LLH filters, and time helpers.

## Control Flow
- This header mostly defines state and inline helpers; control flow emerges in users that iterate `for_each_hwfn()`, choose `QED_LEADING_HWFN()` or affinity HWFNs, and branch on personality/chip macros.
- Doorbell address helpers compute PF and VF doorbell offsets from CIDs and DEMS fields before callers write to the doorbell BAR.
- `qed_concrete_to_sw_fid()` extracts VF/PF bits from a concrete FID and returns the software function ID used by resource and virtualization code.
- Resource macros call `qed_get_hsi_def_val()` at runtime so source files can use `NUM_OF_*()` abstractions without hard-coding chip-specific limits.

## Dependencies
- Includes Linux kernel headers for types, MMIO, firmware, interrupts, lists, mutexes, PCI, allocation, strings, workqueues, zlib, hash tables, and the public `linux/qed/qed_if.h`.
- Includes QED hardware/firmware interface headers: `qed_debug.h`, `qed_hsi.h`, `qed_dbg_hsi.h`, and `qed_mfw_hsi.h`.
- Many declarations depend on optional build symbols such as `CONFIG_QED_SRIOV` and `CONFIG_QED_LL2`.

## Integration Points
- Included by most QED implementation files to share core private state and helper macros.
- Connects the core device to upper protocol drivers through callback unions and protocol-specific pointers.
- Connects hardware accessors to MMIO BAR mappings created during probe and used by device, interrupt, MCP, context, and queue code.
- Provides prototypes consumed across mandatory and optional objects listed in the QED Makefile.

## Risks
- Because this is a large central header, structural changes can trigger broad rebuilds and subtle ABI-like internal coupling across QED files.
- Many fields are shared across slowpath work, interrupt handlers, recovery, and protocol operations; locking expectations are not encoded in the type definitions.
- Register and doorbell macros perform raw MMIO with limited type checking and rely on valid BAR mappings.
- Conditional fields under feature configs can break builds when callers are not guarded consistently.

## Test/Build Signals
- Build signals include successful compilation across minimal QED and feature-rich combinations with LL2, RDMA, storage, NVMe/TCP, and SR-IOV.
- Runtime signals include correct chip/personality detection, resource counts, doorbell writes, queue selection, interrupt allocation, recovery handling, and protocol callback dispatch.
- Static analysis should pay special attention to MMIO pointer arithmetic, feature-guarded fields, and concurrent access to shared `qed_dev`/`qed_hwfn` state.
