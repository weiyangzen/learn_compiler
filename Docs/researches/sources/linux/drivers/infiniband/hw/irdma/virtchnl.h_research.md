# Research: sources/linux/drivers/infiniband/hw/irdma/virtchnl.h

## Purpose

`virtchnl.h` defines the irdma virtual-channel protocol constants, message structures, register IDs, capability payloads, and exported request APIs used by `virtchnl.c` and other irdma driver code. It describes the wire-format contract between a non-privileged RDMA function and its privileged peer for version negotiation, HMC function allocation, register layout discovery, RDMA capabilities, queue-vector mapping, and vport management.

## Important APIs/Data Structures

- Version constants define supported channel version range: `IRDMA_VCHNL_CHNL_VER_V2`, `IRDMA_VCHNL_CHNL_VER_MIN`, and `IRDMA_VCHNL_CHNL_VER_MAX`.
- Operation-version constants define per-operation payload versions for HMC, register layout, queue-vector map/unmap, vport add/delete, and capabilities.
- Register and register-field IDs enumerate PF-provided register offsets and bitfield locations, including CQP, CQ, AEQ, WQE allocation, doorbell, interrupt dynamic control, and CQP/CQ/FPM field masks.
- `enum irdma_vchnl_ops` defines operation codes: `GET_VER`, `GET_HMC_FCN`, `PUT_HMC_FCN`, `GET_REG_LAYOUT`, `GET_RDMA_CAPS`, `QUEUE_VECTOR_MAP`, `QUEUE_VECTOR_UNMAP`, `ADD_VPORT`, and `DEL_VPORT`.
- Request/response payload structures include `irdma_vchnl_req_hmc_info`, `irdma_vchnl_resp_hmc_info`, `irdma_vchnl_qv_info`, `irdma_vchnl_qvlist_info`, `irdma_vchnl_req_vport_info`, `irdma_vchnl_resp_vport_info`, and `irdma_vchnl_rdma_caps`.
- Generic message wrappers are `struct irdma_vchnl_op_buf` for requests and `struct irdma_vchnl_resp_buf` for responses; both carry context/length metadata and flexible payload arrays.
- `struct irdma_vchnl_init_info`, `struct irdma_vchnl_reg_info`, `struct irdma_vchnl_reg_field_info`, `struct irdma_vchnl_req`, and `struct irdma_vchnl_req_init_info` support initialization, register-layout parsing, and request assembly.
- Prototypes expose virtual-channel initialization and all synchronous request helpers implemented in `virtchnl.c`.

## Control Flow

The header defines the protocol shape rather than executing control flow. Callers initialize virtual-channel state with `irdma_sc_vchnl_init()`, then use specific request helpers. Each helper maps to an `enum irdma_vchnl_ops` code and an operation-version constant. Requests are serialized into `irdma_vchnl_op_buf` with `op_code`, `op_ver`, payload length, context, and payload bytes. Responses arrive as `irdma_vchnl_resp_buf`, carrying the original context, payload length, signed operation return, and payload bytes.

Register-layout discovery uses arrays of `irdma_vchnl_reg_info` followed by `irdma_vchnl_reg_field_info` records, each terminated by invalid IDs. HMC/vport responses return queue-set handles indexed by user priority. Capability responses return hardware revision and CQP timeout values used by the rest of the driver.

## Dependencies

- Includes `hmc.h` and `irdma.h`, which provide shared constants such as `IRDMA_MAX_USER_PRIORITY`, hardware revision enums, and forward-declared driver types.
- Forward-declares `struct irdma_qos` for vport-add QoS output without including the full work-scheduler definition.
- Relies on packed structures for message ABI stability across the virtual channel.
- Depends on `struct irdma_sc_dev` being available to callers that include the broader driver headers.

## Integration Points

- `virtchnl.c` consumes all constants and structures here to assemble, send, validate, and parse virtual-channel messages.
- Device/control initialization uses `irdma_sc_vchnl_init()`, `irdma_vchnl_req_get_caps()`, `irdma_vchnl_req_get_reg_layout()`, and HMC request APIs.
- Gen3 vport/GSI paths use `irdma_vchnl_req_add_vport()` and `irdma_vchnl_req_del_vport()` to coordinate QP1/vport resources and QoS handles.
- Interrupt setup uses AEQ/CEQ vector-map APIs.
- CQP timeout helpers in `utils.c` consume `dev->vc_caps.cqp_timeout_s` and `dev->vc_caps.cqp_def_timeout_s`, which are populated from `irdma_vchnl_rdma_caps`.

## Risks

- The protocol currently advertises only channel version 2. Any peer using older or newer incompatible layouts must be rejected or version-gated carefully.
- Packed flexible-array messages require strict length handling. Incorrect `buf_len`, `resp_len`, or minimum-size constants can cause truncated parsing or ABI mismatch.
- Register IDs and field IDs must remain synchronized with PF-side definitions and local hardware tables. A mismatch can map doorbells or masks incorrectly.
- Capability structure changes require operation-version updates or size checks; `GET_RDMA_CAPS` currently permits variable response size above a small minimum.
- HMC/vport response arrays assume `IRDMA_MAX_USER_PRIORITY` consistency on both sides of the channel.

## Test/Build Signals

- Build failures indicate mismatched declarations with `virtchnl.c` or users of the exported APIs.
- Runtime coverage should validate protocol version negotiation, capability response parsing, register layout parsing, HMC function allocation/free, vector mapping, and vport add/delete.
- ABI tests should verify packed structure sizes and field ordering against the privileged peer implementation.
- No tests live in this header; validation depends on virtual-channel initialization and Gen3 VF/vport hardware bring-up.
