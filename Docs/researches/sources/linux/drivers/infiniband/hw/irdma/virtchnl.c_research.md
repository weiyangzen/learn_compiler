# Research: sources/linux/drivers/infiniband/hw/irdma/virtchnl.c

## Purpose

`virtchnl.c` implements the client side of the irdma virtual channel used by non-privileged functions to negotiate capabilities and request PF-controlled resources. It builds synchronous virtual-channel request messages, sends them through the Gen3 RDMA virtual-channel transport, validates responses, copies response payloads into caller-provided structures, and converts register-layout metadata into local hardware register and mask tables.

## Important APIs/Data Structures

- Local map tables `vchnl_reg_map[]` and `vchnl_regfld_map[]` translate virtual-channel register and field IDs into local irdma register/mask indices.
- `irdma_sc_vchnl_init()` initializes virtual-channel state, negotiates channel version for non-privileged functions, and fetches RDMA capabilities.
- Internal helpers `irdma_alloc_vchnl_req_msg()`, `irdma_free_vchnl_req_msg()`, `irdma_vchnl_req_send_sync()`, and `irdma_vchnl_req_verify_resp()` implement request allocation, serialization, synchronous send, and response validation.
- Resource/configuration requests include `irdma_vchnl_req_get_reg_layout()`, `irdma_vchnl_req_add_vport()`, `irdma_vchnl_req_del_vport()`, `irdma_vchnl_req_aeq_vec_map()`, `irdma_vchnl_req_ceq_vec_map()`, `irdma_vchnl_req_get_ver()`, `irdma_vchnl_req_get_hmc_fcn()`, `irdma_vchnl_req_put_hmc_fcn()`, and `irdma_vchnl_req_get_caps()`.
- `irdma_vchnl_req_get_resp()` parses `struct irdma_vchnl_resp_buf`, checks operation context, validates payload length, propagates remote return codes, and copies response payload bytes.

## Control Flow

Initialization starts with `irdma_sc_vchnl_init()`, which marks the channel up, stores privilege/PF flags and initial hardware revision, and for non-privileged functions requests the maximum supported channel version. It then fetches RDMA capabilities and updates `dev->hw_attrs.uk_attrs.hw_rev` from the PF-provided capability response.

All exported request functions follow the same pattern. They first reject requests if `dev->vchnl_up` is false. They populate `struct irdma_vchnl_req_init_info` with operation code, operation version, optional request payload, and optional response buffer. They then call `irdma_vchnl_req_send_sync()`.

`irdma_vchnl_req_send_sync()` allocates an `IRDMA_VCHNL_MAX_MSG_SIZE` request buffer, embeds a context pointer to the stack `struct irdma_vchnl_req`, copies request payload bytes, serializes access with `dev->vchnl_mutex`, sends the request with `ig3rdma_vchnl_send_sync()`, records the received length in `dev->vc_recv_len`, and parses the response through `irdma_vchnl_req_get_resp()`. Debug logging includes op code, version, request length, expected payload length, and response length.

`irdma_vchnl_req_get_reg_layout()` sends `GET_REG_LAYOUT`, parses a response containing register descriptors followed by register-field descriptors, translates virtual IDs through the local map tables, and updates `dev->hw_regs`, doorbell shortcut pointers, `dev->hw_masks`, and `dev->hw_shifts`. Page-relative and doorbell-offset registers are handled without BAR address conversion; other registers are mapped with `ig3rdma_get_reg_addr()`.

Vector-map requests allocate a variable-length `irdma_vchnl_qvlist_info` for one vector and set either the AEQ or CEQ index while marking the other invalid. Vport add/delete requests pass vport ID and QP1 ID; add-vport copies returned queue-set handles into the supplied QoS array. HMC function requests use a Gen3-specific request/response format and populate HMC function ID and QoS handles.

## Dependencies

- Includes `osdep.h`, `hmc.h`, `defs.h`, `type.h`, `protos.h`, `virtchnl.h`, `ws.h`, `i40iw_hw.h`, and `ig3rdma_hw.h`.
- Uses `ig3rdma_vchnl_send_sync()` as the actual transport and `ig3rdma_get_reg_addr()` for BAR register mapping.
- Uses irdma shared-device state in `struct irdma_sc_dev`, including `vchnl_mutex`, `vc_recv_buf`, `vc_recv_len`, `vc_caps`, `hw_regs`, `hw_masks`, `hw_shifts`, `qos`, `hmc_fn_id`, and `protocol_used`.
- Uses kernel allocation/free, mutex, `struct_size()`, and debug logging helpers.
- Uses constants and message structures declared in `virtchnl.h`.

## Integration Points

- Device initialization calls `irdma_sc_vchnl_init()` before non-privileged functions can use PF-provided capabilities and register layout.
- Hardware initialization uses `irdma_vchnl_req_get_reg_layout()` to populate the register pointers and bit masks needed by shared-code register access.
- Gen3 GSI/vport logic in `verbs.c` uses `irdma_vchnl_req_add_vport()` and `irdma_vchnl_req_del_vport()`.
- Interrupt/vector setup code can use `irdma_vchnl_req_aeq_vec_map()` and `irdma_vchnl_req_ceq_vec_map()`.
- HMC lifecycle code uses `irdma_vchnl_req_get_hmc_fcn()` and `irdma_vchnl_req_put_hmc_fcn()`.

## Risks

- `irdma_vchnl_req_get_resp()` subtracts the response header from `dev->vc_recv_len`; callers rely on the transport returning at least a full response header.
- Response-size validation is operation-specific. Some operations intentionally accept variable or unchecked lengths, so malformed PF responses could leave semantic validation to later code.
- Register-layout parsing uses fixed local maximum counts and sentinel IDs. Missing sentinels, out-of-order fields, or size mismatches can return errors or leave register pointers unset.
- Bitmask construction rejects zero-width and over-64-bit fields, but unknown field IDs are skipped. If a required field is unknown, later hardware programming may fail less directly.
- All synchronous requests serialize on one mutex and use `dev->vc_recv_buf`; concurrent callers depend on this lock for response-buffer safety.
- The file assumes the only supported virtual-channel protocol version is compatible with the structures in `virtchnl.h`.

## Test/Build Signals

- Build coverage should include Gen3 virtual-channel-enabled configurations and ensure register/mask IDs match definitions in the included hardware headers.
- Runtime validation should check successful version negotiation, capability fetch, register-layout parsing, HMC function allocation/free, vector mapping, and vport add/delete.
- Failure testing should inject unsupported versions, bad response context, short responses, invalid register IDs, invalid field widths, and transport errors.
- No standalone tests are present; signals are initialization success, valid populated hardware register pointers/masks, successful vport/QoS setup, and absence of virtual-channel debug errors.
