# Research: sources/linux/include/uapi/drm/drm_ras.h

## Purpose

`drm_ras.h` defines an auto-generated generic netlink UAPI family for DRM RAS (reliability, availability, and serviceability) reporting. It currently exposes discoverable nodes and per-node error counters for DRM devices or components.

## Important APIs/Data Structures

- `DRM_RAS_FAMILY_NAME` is `"drm-ras"` and `DRM_RAS_FAMILY_VERSION` is `1`.
- `enum drm_ras_node_type` currently defines `DRM_RAS_NODE_TYPE_ERROR_COUNTER`.
- Node attributes are `DRM_RAS_A_NODE_ATTRS_NODE_ID`, `DEVICE_NAME`, `NODE_NAME`, and `NODE_TYPE`.
- Error counter attributes are `DRM_RAS_A_ERROR_COUNTER_ATTRS_NODE_ID`, `ERROR_ID`, `ERROR_NAME`, and `ERROR_VALUE`.
- Commands are `DRM_RAS_CMD_LIST_NODES` and `DRM_RAS_CMD_GET_ERROR_COUNTER`.
- `*_MAX` constants are generated from internal sentinel values and bound accepted attribute/command IDs.

## Control Flow

The intended netlink flow is: userspace opens the `drm-ras` generic netlink family, sends `LIST_NODES` to enumerate RAS nodes, filters nodes by `NODE_TYPE`, then sends `GET_ERROR_COUNTER` with a node/error identifier to retrieve the current counter value. The header itself has no handlers; it only defines message IDs and attributes.

## Dependencies

This header is generated from `Documentation/netlink/specs/drm_ras.yaml` by the YNL generator. It does not include other headers and relies on generic netlink/YNL consumers to provide message encoding, policy handling, and integer types where needed.

## Integration Points

- DRM drivers that publish reliability counters expose them through the generated `drm-ras` generic netlink family.
- Userspace monitoring tools can discover device and node names without knowing a driver-specific ioctl.
- Kernel netlink policy code must stay synchronized with the generated attribute and command IDs.
- Build tooling integration is documented by the regeneration note: `tools/net/ynl/ynl-regen.sh`.

## Risks

- The file is generated; manual edits would be lost or diverge from the YAML source.
- Existing command and attribute values are ABI. Renumbering or reusing IDs would break monitoring tools.
- Only error-counter node type is currently defined, so future node types need additive expansion with clear userspace fallback behavior.
- Error values are represented by generic attributes, so userspace must understand counter width and signedness from the netlink spec/policy rather than from C structs in this header.

## Test/Build Signals

- Regeneration from the YAML spec should produce no unexpected diff.
- Generic netlink selftests should validate family discovery, `LIST_NODES`, `GET_ERROR_COUNTER`, max attribute bounds, and unknown-attribute rejection.
- Monitoring tools should handle empty node lists, unknown node types, and newly added attributes without failing.
