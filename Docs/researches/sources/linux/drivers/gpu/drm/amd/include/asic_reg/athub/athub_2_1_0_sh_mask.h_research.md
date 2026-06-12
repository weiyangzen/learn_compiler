# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_1_0_sh_mask.h

## Purpose

`athub_2_1_0_sh_mask.h` is a generated-style AMDGPU register bitfield header for the ATHUB 2.1.0 hardware block. It does not contain executable code; it defines preprocessor constants that describe bit shifts and masks for ATHUB register fields. Driver code can combine these constants with matching register-address definitions to read, write, or compose values for ATS/ATC translation controls, PCIe ATS/PASID/PRI configuration, VMID/PASID mapping status, XPB routing and peer BAR mapping, and RPB arbitration/queue/performance controls.

The file is protected by `_athub_2_1_0_SH_MASK_HEADER` and is organized by hardware address blocks:

- `athub_atsdec`: ATS/ATC control, fault handling, VMID/PASID mapping, PCIe ATS/PASID/PRI control, interrupt credit, and ATC performance counters.
- `athub_xpbdec`: XPB router aperture/destination maps, crosslink/grouping configuration, peer-to-peer BAR mappings, interface status, sticky status, unit ID mappings, and related match masks.
- `athub_rpbdec`: RPB pass-through/block/tag controls, arbitration and switch controls, CID/EA queues, performance counters, read/write queue patterns, ATS command controls, and SDP/NBIF/DF credit controls.

## Important APIs/Data Structures

There are no C functions, enums, structs, or runtime data structures. The public interface is the macro namespace:

- `REGISTER__FIELD__SHIFT` constants define the low-bit position of a field inside a 32-bit register value.
- `REGISTER__FIELD_MASK` constants define the field mask in its already-shifted register position.
- Full-width fields use masks such as `0xFFFFFFFFL`; single-bit fields use one-bit masks such as `0x00000001L` or `0x80000000L`.
- Repeated register families are expanded as separate macros, for example `ATC_VMID0_PASID_MAPPING` through `ATC_VMID31_PASID_MAPPING`, `ATHUB_PCIE_ATS_CNTL_VF_0` through `ATHUB_PCIE_ATS_CNTL_VF_30`, `XPB_RTR_SRC_APRTR0` through `XPB_RTR_SRC_APRTR13`, and `RPB_PERFCOUNTER0_CFG` through `RPB_PERFCOUNTER3_CFG`.

The file has 2,097 `#define` lines, with roughly paired shift and mask definitions. Important covered register groups include:

- ATS mode and virtualization: `ATHUB_ATS_MODE_CNTL`, `ATHUB_SHARED_VIRT_RESET_REQ`, `ATHUB_SHARED_ACTIVE_FCN_ID`.
- ATC/ATS operation: `ATC_ATS_CNTL`, `ATC_ATS_CNTL2`, `ATC_ATS_TR_QOS_CNTL`, `ATC_ATS_MISC_CNTL`, `ATC_ATS_SDPPORT_CNTL`.
- Fault reporting: `ATC_ATS_FAULT_CNTL`, `ATC_TRANS_FAULT_RSPCNTRL`, `ATC_ATS_FAULT_STATUS_INFO`, `ATC_ATS_FAULT_STATUS_ADDR`, `ATC_ATS_FAULT_STATUS_INFO2`.
- PCIe ATS/PASID/PRI: `ATHUB_PCIE_ATS_CNTL`, `ATHUB_PCIE_PASID_CNTL`, `ATHUB_PCIE_PAGE_REQ_CNTL`, `ATHUB_PCIE_OUTSTAND_PAGE_REQ_ALLOC`, `ATHUB_COMMAND`, and per-VF ATS enable registers.
- VMID/PASID status and mappings: `ATC_VMID_PASID_MAPPING_UPDATE_STATUS`, `ATC_ATS_VMID_STATUS`, `ATC_ATS_STATUS`, VMID snapshot status registers, and `ATC_VMID*_PASID_MAPPING`.
- XPB routing and mapping: `XPB_RTR_SRC_APRTR*`, `XPB_RTR_DEST_MAP*`, `XPB_CLG_*`, `XPB_P2P_BAR*`, `XPB_PEER_SYS_BAR*`, `XPB_INTF_*`, and unit ID mapping groups.
- RPB controls: `RPB_*_CNTL`, `RPB_*_CONF`, `RPB_*_QUEUE_*`, `RPB_PERFCOUNTER*`, `RPB_ATS_CNTL*`, and SDP/NBIF/DF credit controls.

## Control Flow

This header has no control flow. Inclusion order and macro expansion are the only compile-time behavior:

1. A C source or another AMDGPU register header includes this file, normally together with address-offset definitions for the same ASIC block.
2. Callers use the `_MASK` macros to preserve or clear fields in register values and use `__SHIFT` macros to position field payloads.
3. The resulting values are passed to AMDGPU register access helpers elsewhere in the driver.

Because there is no executable logic, behavioral sequencing lives in the consuming driver code. This file only supplies the bit layout contract that those sequences depend on.

## Dependencies

The file has no `#include` directives and no direct dependency on kernel types. Its dependencies are implicit:

- It assumes consumers use compatible 32-bit register access paths.
- It is intended to pair with ATHUB 2.1.0 register offset/address headers, commonly named with the same ASIC block and version.
- It depends on the hardware specification that generated these field positions. The masks and shifts must match the ATHUB 2.1.0 register map exactly.
- It uses C preprocessor syntax and long integer suffixes (`L`) for mask literals, so consumers must include it from C/C-compatible preprocessing contexts.

## Integration Points

The integration surface is AMDGPU low-level hardware programming:

- Memory translation setup uses ATS/ATC macros to enable or disable ATC, PRI, PASID, host/guest translation behavior, translation stall behavior, QoS credits, and default page fields.
- Virtualization and SR-IOV code can use shared reset, active function, per-VF ATS enable, and VMID/PASID mapping macros to manage PF/VF state.
- Fault handling and diagnostics can decode fault status registers using `FAULT_TYPE`, `VMID`, `STATUS`, page address high/low, invalidation, page request, VF, and VFID fields.
- Power and clock-management paths can use `ATHUB_MISC_CNTL`, `ATHUB_MEM_POWER_LS`, and ATCL2 powered-down status fields.
- Performance instrumentation can program ATC and RPB performance counter selector, trigger, enable, clear, compare, and result-control fields.
- Data-routing configuration can use XPB aperture, destination map, P2P BAR, peer system BAR, CLG match/mask, and unit ID mapping fields.
- Request path arbitration can use RPB queue, switch, tag, pass-through, VC switch, ATS command, and credit-control fields.

## Risks

- Any incorrect shift or mask silently changes hardware programming semantics and can cause translation faults, broken PCIe ATS/PASID/PRI behavior, VMID/PASID corruption, bad peer-to-peer routing, or unstable queue arbitration.
- The file is version-specific. Reusing these macros with a different ATHUB revision can program the wrong bits even if register names look similar.
- Reserved masks are present for some registers. Consumers should avoid setting reserved fields unless the hardware programming guide explicitly requires a value.
- Repeated families such as per-VMID and per-VF macros are easy to index incorrectly in hand-written code because this header exposes them as discrete names rather than arrays.
- Full-width and high-bit masks use signed-looking `L` literals such as `0x80000000L`; consumers should keep register values in unsigned 32-bit types to avoid sign-extension surprises in expressions or logging.
- This file does not validate field values. Callers must ensure values are range-limited before shifting and masking.

## Test/Build Signals

- A normal C compile is the primary signal: any typo in macro names used by consumers will surface as a build failure.
- There are no unit-testable functions in this file. Useful validation is structural and integration-oriented: verify that each field has the expected `__SHIFT`/`_MASK` pair, that masks align with shifts, and that generated output matches the authoritative hardware register database.
- Driver-level smoke tests should exercise GPU initialization paths that program ATHUB, ATS/ATC enablement, PASID/PRI configuration, VMID/PASID mapping, and fault handling.
- Virtualization or SR-IOV testing should cover PF/VF reset and per-VF ATS enable paths because this header includes shared function-state and VF register fields.
- Diagnostics and performance-counter tests should confirm that ATC/RPB counter programming, clear, enable, trigger, and result reads produce plausible values on ATHUB 2.1.0 hardware.
