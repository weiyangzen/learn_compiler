# Research: sources/linux/include/sound/sof/ext_manifest4.h

## Purpose
Defines version 4 SOF extended manifest structures for firmware binary headers, modules, segment descriptors, hashes, UUIDs, and module configuration metadata.

## Important APIs/Data Structures
- Structures: `sof_ext_manifest4_hdr`, `sof_man4_fw_binary_header`, `sof_man4_segment_desc`, `sof_man4_module`, `sof_man4_module_config`.
- Key macros/constants include `__SOF_FIRMWARE_EXT_MANIFEST4_H__`, `SOF_EXT_MAN4_MAGIC_NUMBER`, `MAX_MODULE_NAME_LEN`, `MAX_FW_BINARY_NAME`, `DEFAULT_HASH_SHA256_LEN`, `SOF_MAN4_FW_HDR_OFFSET`, `SOF_MAN4_FW_HDR_OFFSET_CAVS_1_5`.

## Control Flow
The loader locates the manifest at the declared offset, validates the magic, reads binary/module headers, then processes segment and module descriptors to understand image layout and modules.

## Dependencies
Direct includes: `<linux/uuid.h>`.

## Integration Points
Used by SOF firmware loading and module metadata handling, especially on platforms that package firmware with manifest4 records.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
