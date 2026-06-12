# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_dev_api.h

## Purpose
This header defines the paravirtual hardware/software ABI between the PVRDMA Linux driver and the VMware device. It covers device versions, MMIO register offsets, capability structures, shared-region layout, events, command opcodes, and command request/response payloads.

## Important APIs/Data Structures
Important macros include `PVRDMA_VERSION`, version gates, page-directory bit extraction, `PVRDMA_SUPPORTED()`, and register offsets such as `PVRDMA_REG_REQUEST`, `PVRDMA_REG_ERR`, and `PVRDMA_REG_IMR`. Key structures are `pvrdma_device_caps`, `pvrdma_device_shared_region`, `pvrdma_ring_page_info`, `pvrdma_eqe`, `pvrdma_cqne`, command header/response header structs, command-specific structs for UC/PD/MR/CQ/SRQ/QP/GID binding, and `union pvrdma_cmd_req`/`resp`.

## Control Flow
Probe fills the shared region, writes its DMA address to the device, then reads capabilities. Runtime code builds command union instances, posts them through `pvrdma_cmd_post()`, and receives matching response unions. Interrupt handlers consume `pvrdma_eqe` and `pvrdma_cqne` ring entries.

## Dependencies
It includes Linux types and `pvrdma_verbs.h`. It is consumed by `pvrdma.h` and all implementation files that speak device commands.

## Integration Points
This is the device contract for PVRDMA. Any VMware device or userspace ABI version mismatch shows up through these layouts and version checks.

## Risks
ABI layout changes are high risk, especially packed shared-region fields and response variants for QP handles. Version macros gate RoCE and 64-bit PFN behavior; incorrect gating can break older virtual devices.

## Test/Build Signals
Build signals include successful compilation of all command users. Runtime signals include probe accepting `PVRDMA_SUPPORTED()`, commands receiving expected ack values, and event rings decoding valid event types.
