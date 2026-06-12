# Research: sources/linux/include/uapi/rdma/ib_user_ioctl_verbs.h

## Purpose
Defines typed constants and small structures used by the modern RDMA uverbs ioctl ABI. It covers access flags, QP/SRQ/WQ types, QP creation flags, query-port capabilities, IPsec ESP flow action payloads, counter reads, MR advice, driver IDs, and GID table entries.

## Important APIs/Data Structures
- `RDMA_UAPI_PTR` standardizes pointer fields as aligned 64-bit values.
- `enum ib_uverbs_access_flags`, `ib_uverbs_srq_type`, `ib_uverbs_wq_flags`, `ib_uverbs_qp_type`, `ib_uverbs_qp_create_flags`, and query-port flag enums define common values used by ioctl attributes.
- `struct ib_uverbs_flow_action_esp_*`, `ib_uverbs_query_port_resp_ex`, `ib_uverbs_qp_cap`, and `ib_uverbs_gid_entry` are typed payload fragments.
- `enum rdma_driver_id` assigns stable provider identifiers for the ioctl header.

## Control Flow
- Attribute schemas from `ib_user_ioctl_cmds.h` refer to these constants to interpret access, object type, flags, and response payloads.
- Optional access flags occupy a defined optional range so new user space can ask for features without breaking older kernels that reject mandatory unknown bits.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/ib_user_verbs.h>`.

## Integration Points
- Bridges legacy struct-based verbs definitions and the modern attribute-based ioctl path.
- Provider headers include these definitions when adding driver-specific ioctl objects or when reusing common flags.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Optional and mandatory flag ranges have different compatibility behavior; misclassifying a feature can break forward/backward compatibility.
- `rdma_driver_id` values are stable identifiers and must not be reused for different providers.

## Test/Build Signals
- Build signal is successful compilation of rdma-core and provider code using shared enums.
- Runtime signals include successful registration/query of MR, QP, flow-action, and GID-table operations through `RDMA_VERBS_IOCTL`.

