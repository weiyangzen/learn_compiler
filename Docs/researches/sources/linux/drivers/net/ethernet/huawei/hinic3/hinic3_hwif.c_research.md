# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hwif.c

## Purpose
Implements the low-level hardware interface for MMIO register access, function attribute discovery, doorbell/DWQE area allocation, MSI-X mask/resend control, PF status, PPF election, and HWIF lifecycle.

## Important APIs/Data Structures
Exports register read/write helpers, doorbell toggling, DB/DWQE allocation/free, PF status get/set, HWIF init/free, MSI-X state/resend/auto-mask helpers, and function ID accessors. Internal bitfield macros parse `FUNC_ATTR*` registers into `struct hinic3_func_attr`.

## Control Flow
`hinic3_init_hwif()` allocates `struct hinic3_hwif`, sets BAR base pointers, initializes the doorbell bitmap, waits for management-init status, reads and validates function attributes, waits for doorbell/outbound enablement, elects PPF for PFs, disables all MSI-X vectors, and sets PF status to INIT. Register access selects MGMT or CFG BAR based on encoded high bits. DB allocation finds a free 4K area and optionally returns the DWQE offset in the same page.

## Dependencies
Depends on Linux MMIO and bitfield APIs, CSR register definitions, common wait helper `hinic3_wait_for_timeout()`, PCI BAR mappings stored by `hinic3_lld.c`, and `hinic3_hwdev.h` root state.

## Integration Points
All CSR users route through `hinic3_hwif_read_reg()` and `hinic3_hwif_write_reg()`. Event queues, mailbox, hardware common commands, IRQ setup, and NIC IO use MSI-X and doorbell helpers. PCI probe calls this through `hinic3_hwdev.c` after BAR mapping.

## Risks
Wrong BAR selection or endian handling affects all register access. `hinic3_toggle_doorbell()` writes the same field twice, which is harmless but suggests this path should be checked against hardware documentation. DB bitmap indexes are derived from pointer distance; invalid frees could clear the wrong bit.

## Test/Build Signals
Probe validates readiness waits, attribute parsing, and DB area setup. Runtime tests should cover PF/VF paths because VF CFG base is offset and has no MGMT BAR. Queue open paths exercise DB allocation and MSI-X state changes.
