# Research: sources/linux/include/uapi/sound/sof/header.h

## Purpose
This UAPI header defines generic SOF ABI data headers and topology manifest TLVs for non-IPC binary payloads.

## Important APIs/Data Structures
`sof_abi_hdr` wraps opaque component data with magic, type/parameter ID, payload size, ABI version, reserved words, and flexible data. `sof_manifest_tlv` represents manifest items, and `sof_manifest` records ABI version plus a count of TLV items. `SOF_MANIFEST_DATA_TYPE_NHLT` identifies NHLT manifest data.

## Control Flow
Topology or component parsers validate `sof_abi_hdr`, check magic/ABI, then interpret `data[]` according to `type`. Manifest parsers iterate `count` TLVs and dispatch by TLV type.

## Dependencies
It includes `<linux/types.h>` and uses fixed little-endian fields for manifest data.

## Integration Points
It integrates with SOF topology binary payloads, component private data, IPC3/IPC4 parameter transport, and tools that produce manifests.

## Risks
Flexible arrays require strict size checks. IPC3 and IPC4 share the same wrapper but assign different meanings to `type`, so consumers must branch on `magic`.

## Test/Build Signals
Runtime signals include accepted ABI headers, correct TLV iteration, and rejection of malformed sizes, unsupported magic, or incompatible ABI versions.
