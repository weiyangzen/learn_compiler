# Research: sources/linux/include/uapi/linux/mrp_bridge.h

## Purpose
This header defines bridge netlink structures for MRP/MRA ring roles, states, test intervals, and manager/control attributes.

## Important APIs/Data Structures
Named enums include `br_mrp_ring_role_type`, `br_mrp_in_role_type`, `br_mrp_ring_state_type`, `br_mrp_in_state_type`, `br_mrp_port_state_type`, `br_mrp_port_role_type`, `br_mrp_tlv_header_type`, `br_mrp_sub_tlv_header_type`. The header exports 7 object-like macros and 0 function-like helper macros; dominant macro families are `MRP_DEFAULT` (1), `MRP_DOMAIN` (1), `MRP_FRAME` (1), `MRP_MANUFACTURE` (1), `MRP_MAX` (1), `MRP_OUI` (1), `MRP_VERSION` (1). Representative macros: `MRP_MAX_FRAME_LENGTH` = `200`, `MRP_DEFAULT_PRIO` = `0x8000`, `MRP_DOMAIN_UUID_LENGTH` = `16`, `MRP_VERSION` = `1`, `MRP_FRAME_PRIO` = `7`, `MRP_OUI_LENGTH` = `3`, `MRP_MANUFACTURE_DATA_LENGTH` = `2`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<linux/if_ether.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mrp_bridge.h_research.md`; no checklist state is modified.
