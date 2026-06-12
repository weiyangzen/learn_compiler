# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgv_sriovmsg.h

## Purpose
`amdgv_sriovmsg.h` defines the packed shared-memory and mailbox ABI used between SR-IOV physical functions and virtual functions. It describes init-data layout, PF-to-VF and VF-to-PF information blocks, feature flags, RAS telemetry, mailbox request/response IDs, and checksum support.

## Important APIs/Data Structures
- Layout constants define v1 region sizes and offsets for VBIOS, PF2VF, VF2PF, bad-page, RAS telemetry, data-exchange, and TMR regions.
- `struct amd_sriov_msg_init_data_header` describes v2 dynamic init-data table offsets.
- `union amd_sriov_msg_feature_flags`, `union amd_sriov_reg_access_flags`, and `union amd_sriov_ras_caps` describe host-supported features, VF register access methods, and RAS capability blocks.
- `struct amd_sriov_msg_pf2vf_info` and `struct amd_sriov_msg_vf2pf_info` are 1 KB packed communication records.
- Mailbox enums define guest-to-host requests and host-to-guest responses.
- `struct amdsriov_ras_telemetry` packages RAS counters, CPER dump metadata, critical-hit state, and UniRAS buffers.
- `amd_sriov_msg_checksum()` is declared as the shared checksum helper.

## Control Flow
This header has no executable control flow. Its data flow is ABI-oriented: host firmware/driver fills init headers and PF2VF fields, guest driver fills VF2PF fields, both sides validate checksums, and mailbox messages signal access, reset, init-data, and RAS events.

## Dependencies
It uses fixed-width integer types and Linux compile-time `_Static_assert` checks. It deliberately uses `#pragma pack(push, 1)` and `__packed` for PF/VF memory layout stability.

## Integration Points
AMDGPU SR-IOV code, firmware mailbox handlers, PSP/VF initialization, RAS telemetry consumers, bad-page exchange, guest driver reporting, and host debug paths consume these structures as a binary contract.

## Risks
- Any field reorder, packing change, or size drift breaks PF/VF ABI compatibility.
- Reserved-size macros must remain consistent with filled fields; the static asserts catch only total block size and some array constraints.
- Bitfield layout is compiler-sensitive in general, so this contract depends on the kernel/compiler ABI used by both sides.
- Version mismatches between PF2VF and VF2PF require careful negotiation using the header version fields.

## Test/Build Signals
Build signals include `_Static_assert` success for 1 KB PF2VF/VF2PF records, RAS telemetry fitting in 64 KB, and ucode reserve constraints. Runtime signals include checksum validation, mailbox version negotiation, correct VF initialization data, and RAS telemetry/bad-page messages being interpreted by both PF and VF.
