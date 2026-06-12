# Research: sources/linux/drivers/staging/rtl8723bs/hal/Hal8723BReg.h

## Purpose

`Hal8723BReg.h` defines a small set of RTL8723B hardware register addresses used by the HAL and coexistence/data-path code. It is a constants-only header for MAC, TXDMA, protocol, EDCA, and WMAC register offsets.

The header gives symbolic names to chipset-specific addresses so C code can avoid scattering raw literals for common 8723B registers.

## Important APIs/Data Structures

This file exports no functions or structs. Its important definitions are register-offset macros:

- `REG_C2HEVT_CMD_SEQ_88XX` and `REG_C2HEVT_CMD_LEN_88XX` for C2H event command sequencing and length.
- `REG_DWBCN1_CTRL_8723B` for TXDMA beacon control.
- `REG_FWHW_TXQ_CTRL_8723B`, `REG_ARFR0_8723B`, `REG_ARFR1_8723B`, `REG_CCK_CHECK_8723B`, `REG_AMPDU_MAX_TIME_8723B`, `REG_AMPDU_MAX_LENGTH_8723B`, `REG_DATA_SC_8723B`, and `REG_MAX_AGGR_NUM_8723B` for protocol/TX aggregation/rate fallback controls.
- `REG_PIFS_8723B` for EDCA timing.
- `REG_RX_PKT_LIMIT_8723B` and `REG_TRXPTCL_CTL_8723B` for WMAC receive and transmit/receive protocol control.

The include guard is `__INC_HAL8723BREG_H`.

## Control Flow

There is no executable control flow. Inclusion of this header makes the register macros available to code that performs MMIO/register reads and writes elsewhere in the driver.

## Dependencies

The header has no includes and no type dependencies. It assumes common bit/register accessors are provided by the C files that include it. The values are specific to RTL8723B and should not be reused for unrelated chips without confirming the register map.

## Integration Points

- HAL implementation files can use these offsets with `rtw_hal_set_hwreg()`, direct read/write wrappers, or coexistence callbacks.
- Bluetooth coexistence code in the same HAL area manipulates related protocol registers such as ARFR, AMPDU max time, and coexistence counters; this header provides named equivalents for some of those addresses.
- Core WLAN utilities and transmit path indirectly depend on these registers through HAL abstractions that set AMPDU, EDCA, queue, and CAM behavior.

## Risks

- A wrong register offset can silently misconfigure hardware, especially because many access sites use raw constants nearby. Keeping symbolic names synchronized with the RTL8723B register map matters.
- This header only covers a small subset of used registers; mixed use of macros and numeric literals makes auditing harder.
- The `88XX` suffix on C2H event macros may imply shared-family use, while the file is specifically guarded/named for 8723B. Reuse should be checked carefully.

## Test/Build Signals

Build signal is straightforward: including this header should compile without additional dependencies. Runtime validation is indirect through features controlled by these registers: C2H event parsing, beacon DMA behavior, rate fallback, AMPDU timing/length, EDCA PIFS behavior, and RX packet limits.
