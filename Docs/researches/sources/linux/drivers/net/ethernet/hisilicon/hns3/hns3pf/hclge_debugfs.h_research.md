# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.h

## Purpose

`hclge_debugfs.h` defines the small data model shared by HCLGE PF debugfs code and related diagnostics. It supplies management-table masks, DFX register BD-count offsets, debug command payload structures, formatting constants, VLAN debug state, and the shared debug command sender prototype.

## Important APIs/Data Structures

- `hclge_dbg_cmd_send(struct hclge_dev *hdev, struct hclge_desc *desc_src, int index, int bd_num, enum hclge_opcode_type cmd)` is the exported helper used to send indexed debug read commands.
- `struct hclge_qos_pri_map_cmd` models packed priority-to-TC fields and VLAN priority.
- `struct hclge_dbg_bitmap_cmd` provides both byte and individual-bit views for simple status bitmaps.
- `struct hclge_dbg_reg_common_msg` ties a DFX register command to a message count, BD-count offset, and opcode.
- `struct hclge_dbg_tcam_msg` identifies a Flow Director TCAM stage and location.
- `struct hclge_dbg_dfx_message` pairs validity flags with DFX field labels.
- `struct hclge_dbg_reg_type_info` maps a debug command to DFX labels and command metadata.
- `struct hclge_dbg_func` maps a debug command to either buffer-based or seq_file read callbacks.
- `struct hclge_dbg_status_dfx_info`, `struct hclge_dbg_item`, and `struct hclge_dbg_vlan_cfg` support formatted status, table items, and VLAN offload/filter reporting.

## Control Flow

The header contains no runtime control flow. It defines the structures consumed by `hclge_debugfs.c`, which fills command descriptors, decodes returned bitfields, and formats seq_file output. Constants such as `HCLGE_DBG_DFX_*_OFFSET` drive later queries for firmware-reported descriptor counts.

## Dependencies

The file includes `linux/etherdevice.h` and `hclge_cmd.h`. Through `hclge_cmd.h`, it depends on command descriptor definitions and `enum hclge_opcode_type`.

## Integration Points

The definitions integrate debugfs read dispatch with HCLGE firmware command descriptors. `hclge_err.h` includes this header so error handling can reuse debug command structures and `hclge_dbg_cmd_send()` for module register dumps. VLAN, management table, FD TCAM, and QoS debug code all rely on the structures declared here.

## Risks

Bitfield layout in `struct hclge_qos_pri_map_cmd` and `struct hclge_dbg_bitmap_cmd` must match how descriptor bytes are interpreted on supported builds. Label length and output buffer constants must stay large enough for diagnostic names. DFX offset constants must remain synchronized with firmware's BD-count response layout.

## Test/Build Signals

Compile signals include type compatibility with `hclge_debugfs.c` and `hclge_err.c`. Runtime signals are successful debugfs register/DFX dumps, correct priority/VLAN decoding, and absence of invalid BD-count lookups for the offsets defined here.
