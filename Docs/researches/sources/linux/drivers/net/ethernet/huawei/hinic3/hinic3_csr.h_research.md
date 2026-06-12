# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_csr.h

## Purpose
Defines the HINIC3 control/status register address map used by the hardware interface, mailbox, MSI-X, and event queue code. It centralizes CFG and MGMT register flags so register users can pass one encoded address into `hinic3_hwif_read_reg()` and `hinic3_hwif_write_reg()`.

## Important APIs/Data Structures
This header exports only macros. Important groups are function attribute registers (`HINIC3_CSR_FUNC_ATTR0_ADDR` through `ATTR6`), mailbox data/control/result offsets, MSI-X clear/mask fields, DMA attribute table addresses, and AEQ/CEQ indirect/control/index/page-address registers. `HINIC3_MSI_CLR_INDIR_SET()` wraps `FIELD_PREP()` for MSI-X control writes, while `HINIC3_EQ_INDIR_IDX_ADDR()` selects AEQ or CEQ indirect-index registers.

## Control Flow
There is no runtime control flow. The encoded register values are consumed by callers that choose between CFG and MGMT BARs, write queue IDs into indirect-index registers, then access associated control or producer/consumer registers.

## Dependencies
The macros depend on kernel bit helpers such as `BIT()`, `GENMASK()`, and `FIELD_PREP()` being included by users. They also refer to the `HINIC3_AEQ` selector from the event queue type definitions.

## Integration Points
`hinic3_hwif.c` decodes the top flag bits to select MMIO bases. `hinic3_eqs.c` uses the EQ addresses to program AEQ/CEQ pages, control registers, and indices. `hinic3_mbox.c` uses mailbox offsets for data writes and write-back status DMA addresses. `hinic3_hwdev.c` programs DMA attributes through this address map.

## Risks
The register flag encoding is a cross-file contract: any mismatch between flags and `hinic3_reg_addr()` would direct MMIO to the wrong BAR. Indirect EQ register access requires callers to write the queue ID first; the header cannot enforce that ordering.

## Test/Build Signals
Build coverage should catch missing bitfield helper includes in users. Hardware validation should exercise PF and VF paths because VF CFG registers use `HINIC3_VF_CFG_REG_OFFSET` while PF paths can also use MGMT registers.
