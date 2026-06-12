# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.h

## Purpose

`hal_qcc2072.h` is the public declaration header for the QCC2072 Wi-Fi 7 HAL implementation. It exposes the chip register table, operation table, and descriptor offset helpers used outside `hal_qcc2072.c`.

## Important APIs/Data Structures

- `extern const struct ath12k_hw_regs qcc2072_regs` declares the QCC2072 register offset table.
- `extern const struct hal_ops hal_qcc2072_ops` declares the operation vector installed for QCC2072 hardware.
- `ath12k_hal_rx_desc_get_mpdu_start_offset_qcc2072()` returns the offset of the MPDU start TLV/tag within the QCC2072 RX descriptor.
- `ath12k_hal_rx_desc_get_msdu_end_offset_qcc2072()` returns the offset of the MSDU end TLV/tag within the QCC2072 RX descriptor.

## Control Flow

This header has no executable flow. Its declarations let `hal.c` reference the QCC2072 register and operation tables during hardware-version selection, and let code that needs descriptor offsets call QCC2072-specific helpers without knowing the descriptor layout.

## Dependencies

The header includes `../hal.h` and Wi-Fi 7 `hal.h` for `struct ath12k_hw_regs`, `struct hal_ops`, and related HAL types. It depends on the implementation in `hal_qcc2072.c` to provide the declared symbols.

## Integration Points

`hal.c` includes this header to populate the `ATH12K_HW_QCC2072_HW10` map entry. Descriptor users can include it when they need QCC2072 MPDU-start or MSDU-end offsets. The declarations keep QCC2072 implementation details separate from the common HAL initialization path.

## Risks

- The header does not have its own include guard, unlike `hal_qcn9274.h`; repeated inclusion currently relies on the included headers and compiler behavior tolerating duplicate extern declarations.
- If the descriptor layout changes in `hal_qcc2072.c` or the RX descriptor definitions, the exported offset helper semantics must remain aligned with common RX consumers.

## Test/Build Signals

Compilation should confirm the extern declarations match the definitions in `hal_qcc2072.c`. Runtime coverage is indirect: QCC2072 hardware should initialize through the registered `hal_qcc2072_ops`, and any user of the exported descriptor offsets should parse MPDU start and MSDU end locations correctly.
