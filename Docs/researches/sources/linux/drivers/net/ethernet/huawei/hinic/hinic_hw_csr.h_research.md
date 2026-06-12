# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_csr.h

## Purpose

This header centralizes CSR register offsets and address-calculation macros for the HiNIC hardware interface. It describes function attributes, DMA attributes, PPF election, API command chains, MSI-X controls, and AEQ/CEQ register regions.

## Important APIs/Data Structures

- Function attribute registers are `HINIC_CSR_FUNC_ATTR0_ADDR` through `HINIC_CSR_FUNC_ATTR5_ADDR`.
- DMA and PPF election macros compute per-entry CSR offsets via `HINIC_CSR_DMA_ATTR_ADDR` and `HINIC_CSR_PPF_ELECTION_ADDR`.
- API command registers are grouped under `HINIC_CSR_API_CMD_*_ADDR`.
- MSI-X control/count registers are addressed with `HINIC_CSR_MSIX_CTRL_ADDR` and `HINIC_CSR_MSIX_CNT_ADDR`.
- AEQ/CEQ page, control, consumer, and producer register macros are split by queue type but share stride constants.

## Control Flow

- Hardware interface initialization reads function attribute CSRs to derive function type, queue counts, IRQ count, and VF offset.
- EQ initialization writes per-page physical addresses, control registers, and producer/consumer indices using the EQ macros.
- MSI-X helpers update interrupt control and resend counter CSRs.
- API command and management transport code uses the API command chain register map to communicate with management CPU.

## Dependencies

- This header has no includes beyond its guard and defines constants used by other listed files.
- `hinic_hw_if.c` uses function, DMA, election, and MSI-X CSR addresses.
- `hinic_hw_eqs.c` uses AEQ/CEQ address macros.
- `hinic_hw_mbox.c` uses mailbox offsets from its own header but relies on the same mapped configuration BAR accessed through `hinic_hw_if`.

## Integration Points

- CSR macros are passed to `hinic_hwif_read_reg` and `hinic_hwif_write_reg`, which handle big-endian register access.
- The EQ code chooses AEQ or CEQ register families through queue-type conditionals.
- Management/API command chain setup depends on the API command CSR block described here.
- PPF election and DMA attribute setup are part of `hinic_init_hwif`.

## Risks

- Offsets and strides are hardware ABI; incorrect constants can write the wrong register block.
- AEQ and CEQ address macros are similar but not interchangeable, so queue type selection must remain correct.
- Consumer-index and page-address registers are programmed before interrupts are requested; stale or wrong values can cause DMA to invalid memory.
- Register endianness is not encoded here and depends on callers using `hinic_hwif_*` helpers.

## Test/Build Signals

- Build signal: all CSR macro users should compile without duplicate or missing register definitions.
- Initialization signal: HWIF, EQ, MSI-X, and API command setup can all resolve their register addresses through this header.
- Runtime signal: debug dumps in EQ paths can read CI/PI addresses derived from these macros when completions stall.
