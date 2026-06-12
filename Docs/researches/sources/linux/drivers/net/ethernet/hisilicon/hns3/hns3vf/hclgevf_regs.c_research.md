# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_regs.c

## Purpose
`hclgevf_regs.c` implements HNS3 VF register dump support for ethtool or HNAE3 diagnostics. It reports a structured snapshot of command queue, common VF, per-ring, and per-TQP-interrupt registers.

## Important APIs/data structures
The exported APIs are `hclgevf_get_regs_len()` and `hclgevf_get_regs()`. Static address lists identify command queue registers, common registers, ring registers, and TQP interrupt registers. The dump format uses packed `struct hclgevf_reg_header` with magic value `0x686e733372656773` and `is_vf = 1`, plus `struct hclgevf_reg_tlv` records tagged by `enum hclgevf_reg_tag`.

## Control flow
`hclgevf_get_regs_len()` calculates the byte length by summing the header, one TLV per register block, one ring TLV per TQP, and one interrupt TLV for each non-misc MSI vector. `hclgevf_get_regs()` writes the firmware version, header, TLVs, and register values in order. Common and command queue values are read from the VF device register space; ring values are read relative to each TQP IO base; TQP interrupt values are offset by vector index.

## Dependencies
The file depends on register constants and `hclgevf_ae_get_hdev()` from `hclgevf_main.h`, common command queue register names from HCLGE common headers, and HNAE3 handle types. It uses `hclgevf_read_dev()` and `readl_relaxed()` for MMIO reads.

## Integration points
`hclgevf_main.c` exposes these functions through `.get_regs_len` and `.get_regs` in `hclgevf_ops`, making them available to upper diagnostics such as ethtool register dump plumbing. The dump format is self-describing through the header and TLV tags.

## Risks
The length calculation must match the write path exactly or callers can under-allocate or overrun dump buffers. Register lists must remain synchronized with hardware revisions and the offsets in `hclgevf_main.h`. The code assumes `num_msi_used >= 1` because vector0 is the misc vector; incorrect MSI accounting would affect interrupt register dumping.

## Test/build signals
Build coverage comes from compiling the VF register helper object and resolving the exported callbacks in `hclgevf_main.c`. Runtime signals are successful ethtool register dump calls, plausible firmware version propagation, TLV lengths matching expected register counts, and no MMIO faults during per-ring/per-vector traversal.
