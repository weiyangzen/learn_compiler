# Research: sources/linux/drivers/infiniband/core/cm_msgs.h

## Purpose

`cm_msgs.h` provides small inline helpers and constants for interpreting and formatting InfiniBand CM wire messages. It hides IBTA bitfield details behind readable helpers used by `cm.c`.

## Important APIs and Data Structures

- `IB_CM_CLASS_VERSION` defines the CM management class version as `2`, matching IB specification 1.2.
- `cm_req_get_qp_type(struct cm_req_msg *req_msg)` reads REQ transport fields and returns an `enum ib_qp_type`.
- `cm_req_set_qp_type(struct cm_req_msg *req_msg, enum ib_qp_type qp_type)` writes REQ transport fields for RC, UC, and XRC initiator usage.
- `enum cm_msg_response` encodes whether REJ/MRA responds to a REQ, REP, or other message.
- `cm_rep_get_qpn(struct cm_rep_msg *rep_msg, enum ib_qp_type qp_type)` returns the correct QPN/EECN field from REP, handling XRC initiator specially.

## Control Flow

When formatting a REQ, `cm.c` calls `cm_req_set_qp_type()` to encode the desired transport service type and, for XRC initiator, the extended transport type. When receiving a REQ, it calls `cm_req_get_qp_type()` to convert wire fields back to RDMA QP type and reject unsupported combinations as `0`.

When processing a REP, `cm.c` calls `cm_rep_get_qpn()` so XRC initiator connections use `CM_REP_LOCAL_EE_CONTEXT_NUMBER`, while other QP types use `CM_REP_LOCAL_QPN`.

REJ and MRA formatting use `enum cm_msg_response` to identify which prior message is being rejected or delayed.

## Dependencies

- `<rdma/ibta_vol1_c12.h>` supplies CM message structures and `IBA_GET`/`IBA_SET` field accessors.
- `<rdma/ib_mad.h>` supplies MAD definitions.
- `<rdma/ib_cm.h>` supplies CM and QP enums, sizes, and public CM structures.
- The helpers assume parameters and returned wire values follow network-byte-order expectations noted in the header comment.

## Integration Points

- Included directly by `cm.c`.
- Converts between public `enum ib_qp_type` values and CM REQ/REP wire fields.
- Provides common response-kind constants for CM REJ and MRA handling.

## Risks

- Unsupported transport field combinations return `0`, so callers must treat that as invalid instead of a valid QP type.
- XRC behavior is split: `IB_QPT_XRC_INI` is encoded in REQ, while REP QPN extraction checks `IB_QPT_XRC_INI` and reads the EECN field.
- Any change to IBTA field macro names or message layouts requires synchronized updates here.
- Byte-order assumptions are important because helpers return `__be32` for `cm_rep_get_qpn()` and use field accessors that operate on wire-format messages.

## Test and Build Signals

- Build failures will catch missing message structures or renamed IBTA field macros.
- Protocol tests should verify REQ encoding/decoding for RC, UC, XRC initiator/target, and unsupported transport values.
- REP handling tests should verify QPN extraction differs correctly for XRC initiator versus ordinary QPs.
