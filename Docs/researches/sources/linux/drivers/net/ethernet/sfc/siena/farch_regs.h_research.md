# Research: sources/linux/drivers/net/ethernet/sfc/siena/farch_regs.h

## Purpose

`farch_regs.h` is the Falcon/Siena hardware register contract for the SFC Siena driver. It contains MMIO register offsets, table base addresses, row counts, step sizes, bitfield least-bit numbers, bitfield widths, enumerated field values, host-memory descriptor/event formats, and pseudo-field definitions used by Falcon-architecture driver code. It does not implement runtime logic; instead, it gives `farch.c` and related hardware code the numeric layout required to populate, extract, and validate hardware registers.

## Important APIs and Data Structures

- Register address macros use the `FR_*` prefix, for example interrupt registers (`FR_AZ_INT_EN_KER`, `FR_AZ_INT_ADR_KER`, `FR_BZ_INT_ISR0`), SRAM/config registers (`FR_AZ_SRM_RX_DC_CFG`, `FR_AZ_SRM_TX_DC_CFG`, `FR_AZ_SRM_CFG`), RX/TX config and flush registers (`FR_AZ_RX_CFG`, `FR_BZ_RX_FILTER_CTL`, `FR_AZ_RX_FLUSH_DESCQ`, `FR_AZ_TX_FLUSH_DESCQ`, `FR_AZ_TX_CFG`), and generated-event register (`FR_AZ_DRV_EV`).
- Table definitions specify base, stride, and capacity for descriptor pointer tables, event queues, buffer tables, filter tables, timers, TX pacing, RSS indirection, MSI-X vectors, and SRAM debug windows.
- Bitfield macros use `FRF_*`, `FSF_*`, or `FPCRF_*` suffixes for least-bit number and width. They are consumed by bitfield helpers such as `EFX_POPULATE_OWORD_*()`, `EFX_SET_OWORD_FIELD()`, and `EFX_QWORD_FIELD()`.
- Enumerator macros use `FFE_*`, `FSE_*`, or `FPCR*` forms for field values such as event codes, descriptor queue sizes, timer modes, RX packet types, header types, SRAM bank sizing, and TX pacing values.
- Host memory structure fields define event and descriptor formats:
  - `EVENT_ENTRY`, `DRIVER_EV`, `GLOBAL_EV`, `LEGACY_INT_VEC`, `RX_EV`, `TX_EV`, `RX_KER_DESC`, `TX_KER_DESC`, `RX_USER_DESC`, `TX_USER_DESC`, and `USER_EV`.
- Pseudo-registers and pseudo-fields add convenience or compatibility definitions where hardware layout requires special handling, such as dword-only RX/TX descriptor update registers and widened MAC address fields.

## Control Flow

This header has no executable control flow. Its "flow" is contractual: driver code selects a register or table macro, combines it with an index/step/page offset where needed, populates fields using the corresponding `*_LBN` and `*_WIDTH` macros, then reads or writes through I/O helpers. For example, queue setup in `farch.c` programs descriptor pointer tables with `FR_BZ_RX_DESC_PTR_TBL` or `FR_BZ_TX_DESC_PTR_TBL`; fast-path doorbells use the pseudo `FR_AZ_RX_DESC_UPD_DWORD_P0` and `FR_AZ_TX_DESC_UPD_DWORD_P0`; event processing extracts `FSF_AZ_EV_CODE`, then RX/TX/driver-specific fields.

Revision ranges are embedded in macro names. The header comment defines `A`, `B`, and `C` as Falcon A1, Falcon B0, and Siena A0. Names such as `FR_AZ_*`, `FR_BZ_*`, and `FR_CZ_*` communicate which hardware revisions a definition applies to, and some compatibility macros assert that legacy and later addresses match.

## Dependencies

- The header depends on the bitfield conventions used by the local driver, where every field has a `*_LBN` and `*_WIDTH`.
- Consumers must include or otherwise have access to `BUILD_BUG_ON_ZERO` and the `EFX_*` bitfield manipulation macros; this file provides constants for those macros rather than stand-alone functions.
- The content is tied to Falcon/Siena hardware documentation and is therefore an ABI-like hardware interface for the driver.

## Integration Points

- `farch.c` is the primary consumer. It uses this header for queue programming, descriptor construction, event decoding, interrupts, fatal-error masks, RSS indirection, TX pacing, filter construction, filter search-limit programming, buffer-table updates, and hardware workarounds.
- `io.h` uses selected register addresses and allowed page-mapped offsets in compile-time guard macros for `efx_writeo_page()`, `efx_writed_page()`, and `efx_writed_page_locked()`.
- Other Siena/Falcon-specific files can share the same constants to avoid duplicating hardware layout information.
- The filter API in `filter.h` is translated by `farch.c` into register/table fields defined here, especially RX/TX IP and MAC filter table layouts.

## Risks

- Offsets and field widths are correctness-critical. A single wrong bit position can program unrelated hardware behavior, misdecode an event, or corrupt descriptor/filter table entries.
- Revision-specific naming must be respected. Using a Siena-only table or field against older Falcon hardware, or assuming a B0 row count on C0-style hardware, can cause illegal MMIO access or silent misconfiguration.
- Pseudo-registers hide hardware quirks. The dword-only descriptor update macros and widened MAC field aliases must stay consistent with underlying fields and I/O helper assumptions.
- This header is large and mostly declarative, so unused or stale constants can survive without compiler warnings; coverage depends on consumers building every relevant code path.

## Test and Build Signals

- Compile-time checks in consumers, especially `BUILD_BUG_ON()` and `BUILD_BUG_ON_ZERO()` assertions, are the main static safety signal that key offsets and field assumptions still match.
- Successful builds of the Siena driver exercise field-name availability and type compatibility but do not validate numeric correctness.
- Hardware runtime tests should confirm queue init, event decoding, interrupt delivery, filter insertion, RSS table programming, and flush events, because these paths directly depend on the constants in this file.
- Any change to this header should be treated like a hardware ABI change and validated against Falcon/Siena documentation plus device-level tests.
