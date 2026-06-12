# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_regs.h

## Purpose

`hclge_regs.h` declares the PF register dump API for HNS3. It provides the small interface used by ethtool/debug code to query the dump length, fill a dump buffer, and issue the DFX descriptor-count query.

## Important APIs and Data Structures

- Includes `linux/types.h` and `hclge_comm_cmd.h`.
- Forward declarations: `struct hnae3_handle` and `struct hclge_dev`.
- Public functions:
  - `hclge_query_bd_num_cmd_send(struct hclge_dev *hdev, struct hclge_desc *desc)`
  - `hclge_get_regs_len(struct hnae3_handle *handle)`
  - `hclge_get_regs(struct hnae3_handle *handle, u32 *version, void *data)`

## Control Flow

This header has no executable logic. The implementation in `hclge_regs.c` performs the multi-stage register dump: query lengths, frame a header/TLV layout, read direct MMIO registers, fetch firmware-reported registers, and append DFX data.

## Dependencies

- Requires `struct hclge_desc` from the common command header.
- Callers must supply a valid HNAE3 handle that maps to a PF vport and a valid output buffer sized according to `hclge_get_regs_len()`.

## Integration Points

- Used by PF ethtool register dump operations.
- `hclge_query_bd_num_cmd_send()` is also a narrow helper for DFX-count query code and any debug path that needs the same firmware command.

## Risks

- `hclge_get_regs()` returns void, so caller-visible error reporting is limited; callers should size buffers from `hclge_get_regs_len()` and rely on logs for dump failures.
- The interface exposes raw binary dump data without a typed structure, so producer and consumer must agree on the TLV format implemented in the `.c` file.

## Test and Build Signals

- Compile should verify prototype compatibility with `hclge_regs.c`.
- Runtime tests should confirm nonzero dump length, successful version reporting, and parseable TLV data from the filled buffer.
