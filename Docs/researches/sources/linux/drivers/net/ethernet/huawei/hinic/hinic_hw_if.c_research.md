# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_if.c

## Purpose

This file implements the low-level HiNIC hardware interface over PCI BARs. It maps configuration and interrupt registers, waits for hardware readiness, reads function attributes, sets DMA attributes, manages PPF election, controls PF action, doorbell/outbound state, and MSI-X attributes.

## Important APIs/Data Structures

- Public initialization APIs are `hinic_init_hwif` and `hinic_free_hwif`.
- Register helpers exposed through the header are used here to read/write CSR fields in big-endian register format.
- MSI-X helpers are `hinic_msix_attr_set`, `hinic_msix_attr_cnt_clear`, and `hinic_set_msix_state`.
- State helpers are `hinic_outbound_state_get/set`, `hinic_db_state_get/set`, and `hinic_set_pf_action`.
- Function-id helpers are `hinic_glb_pf_vf_offset`, `hinic_global_func_id_hw`, and `hinic_pf_id_of_vf_hw`.

## Control Flow

- `hinic_init_hwif` maps the configuration BAR and interrupt BAR, waits for management/PF readiness, reads attributes from function attribute registers, elects PPF when running as PF, and initializes default DMA attributes.
- `wait_hwif_ready` polls `hwif_ready` until management initialization is visible, and VFs also wait for PF initialization.
- `read_hwif_attr` reads attribute CSRs and `set_hwif_attr` caches function id, PF id, interface id, function type, queue/IRQ counts, DMA attribute count, and global VF offset.
- `set_ppf` writes the PPF election CSR and promotes the function type when election succeeds.
- MSI-X helpers validate indices against the cached interrupt count before writing control/count registers.

## Dependencies

- Uses CSR addresses from `hinic_hw_csr.h`.
- Uses Linux PCI BAR ioremap/unmap, MMIO accessors, delays, and device logging.
- Provides the `struct hinic_hwif` foundation used by every other listed HINIC hardware file.

## Integration Points

- `hinic_hw_dev.c` calls `hinic_init_hwif` first and `hinic_free_hwif` last.
- EQ, CMDQ, IO, mailbox, and management code all use `hinic_hwif_read_reg` and `hinic_hwif_write_reg`.
- Mailbox destination helpers use live function/PF ids from `hinic_global_func_id_hw` and `hinic_pf_id_of_vf_hw`.
- IO bring-up waits for and sets doorbell/outbound state via this layer.

## Risks

- BAR mapping failure or readiness timeout aborts all higher-level hardware initialization.
- Function attribute bitfields are trusted for queue/IRQ allocation sizing.
- PPF election is read-modify-write and may be sensitive to concurrent functions.
- Direct MSI-X mask writes use interrupt BAR offsets, so invalid index validation matters.
- Hardware readiness polling can take up to the configured loop count and reports selftest state only on failure.

## Test/Build Signals

- Build signal: CSR and bitfield macros from the header must match all accessor use in this file.
- Initialization signal: `hinic_init_hwif` succeeds only when both BARs map and readiness bits are observed.
- Runtime signal: queue and interrupt counts cached in `hwif->attr` drive later AEQ/CEQ/MSI-X setup without out-of-range errors.
