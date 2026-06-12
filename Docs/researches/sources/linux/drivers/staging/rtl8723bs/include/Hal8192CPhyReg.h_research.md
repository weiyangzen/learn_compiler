# Research: sources/linux/drivers/staging/rtl8723bs/include/Hal8192CPhyReg.h

## Purpose
This header defines the BB/PMAC/RF register map and bit masks used by the RTL8723B PHY and RF code. Despite the 8192C name, the listed RTL8723BS HAL files use these aliases for page 8/9/A/B/C/D/E PHY registers, RF6052 registers, and common bit masks.

## Important APIs and Data Structures
The header exports constants rather than functions. Important register aliases include `rFPGA0_RFMOD`, `rFPGA0_XA_HSSIParameter*`, `rFPGA0_XA_LSSIParameter`, `rFPGA0_XA_LSSIReadBack`, `TransceiverA_HSPI_Readback`, `rFPGA1_RFMOD`, `rCCK0_System`, `rOFDM*`, `rTxAGC_*`, `RF_CHNLBW`, and RF power/calibration registers. Important masks include `bRFMOD`, `b3WireDataLength`, `b3WireAddressLength`, `bRFSI_RFENV`, `bLSSIReadAddress`, `bLSSIReadEdge`, `bLSSIReadBackData`, `bCCKSideBand`, byte/word/dword masks, and `bMask12Bits`.

## Control Flow
There is no executable control flow. The constants are consumed by register accessor functions that mask and shift fields, program BB mode, read/write RF registers through LSSI/HSSI, set Tx AGC by rate, and adjust CCK/OFDM channel-width sideband state.

## Dependencies
The header has only include guards and macro definitions. Its consumers depend on Linux `BIT`-style macros being available through surrounding includes. In this subset, `rtl8723b_phycfg.c`, `rtl8723b_rf6052.c`, and `rtl8723b_hal_init.c` rely on these definitions.

## Integration Points
`rtl8723b_phycfg.c` uses the RF interface, readback, RF mode, CCK sideband, OFDM, and Tx AGC definitions. `rtl8723b_rf6052.c` uses RF interface and `RF_CHNLBW` definitions. `rtl8723b_hal_init.c` uses `rOFDM0_RxDSP` for notch filtering.

## Risks
These are hard-coded hardware addresses. A wrong value silently redirects register IO and can break RF access, bandwidth switching, power control, or Tx gain. The header name and comments refer to older chips, so maintainers must verify constants are valid for RTL8723B use before reuse. Some masks are broad and rely on caller-side shifting discipline.

## Test and Build Signals
Build signals include successful resolution of all PHY/RF register names used by the listed C files. Runtime signals include successful BB/RF initialization, RF register readback, channel/bandwidth switching, Tx power programming by rate, and notch filter toggling without register access failures.
