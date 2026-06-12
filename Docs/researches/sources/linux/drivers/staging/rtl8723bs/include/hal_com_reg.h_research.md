# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_com_reg.h

## Purpose
This header defines the common MAC, DMA, WMAC, security, power, interrupt, and SDIO register map plus bit masks used throughout the RTL8723BS HAL. It is the primary register-address contract for initialization, RX/TX, power, firmware, C2H, and SDIO operations.

## Important APIs and Data Structures
Important register groups include system configuration (`REG_SYS_FUNC_EN`, `REG_APS_FSMCO`, `REG_MCUFWDL`, `REG_SYS_CFG`), MACTOP (`REG_CR`, `REG_HIMR`, `REG_HISR`, C2H/H2C mailboxes), TX/RX DMA (`REG_RQPN`, `REG_AUTO_LLT`, `REG_RXPKT_NUM`), protocol/EDCA/beacon registers, WMAC filters and MAC/BSSID registers, CAM/security registers, and SDIO local registers. Important masks include RCR bits, CR enable bits, firmware download bits, queue mapping macros, RQPN page macros, beacon control bits, security config bits, SDIO device IDs, SDIO HIMR/HISR bits, and `MASK_SDIO_HISR_CLEAR`.

## Control Flow
There is no executable flow. The macros are used by C files to build register values for power-on, firmware download, queue/page initialization, RX filters, EDCA, CAM programming, beacon control, interrupt masks, SDIO address conversion, and TX/RX FIFO status.

## Dependencies
The header is macro-only and relies on `BIT`/`BIT0` style definitions from included driver/kernel headers. It is included by `hal_com.h`, which makes it available across the listed HAL files.

## Integration Points
`rtl8723b_hal_init.c` uses firmware, efuse, beacon, RCR, CAM, EDCA, C2H, and MACID sleep registers. `sdio_halinit.c` uses power, DMA queue, WMAC, interrupt, SDIO, and calibration-related registers. `sdio_ops.c` uses SDIO local register and interrupt definitions. `rtl8723bs_xmit.c` uses SDIO device IDs and queue constants. `rtl8723bs_recv.c` uses RCR receive configuration bits.

## Risks
Register definitions are hardware ABI. Any incorrect address or mask can cause silent hardware misprogramming. The header mixes common and SDIO-specific constants, so reuse by non-SDIO paths requires care. Some macros use historical names or aliases such as `EFUSE_CTRL`, `MSR`, `RWCAM`, and `WCAMI`, which can obscure the actual register bank.

## Test and Build Signals
Build signals include all register names used by the listed C files resolving. Runtime signals include successful firmware download via `REG_MCUFWDL`, correct RX filter behavior via `REG_RCR`, valid TX queue page allocation through RQPN registers, working SDIO interrupts through HIMR/HISR, CAM programming, and stable beacon/TSF behavior.
