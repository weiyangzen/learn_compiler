# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/reg.h

## Purpose
`reg.h` is the RTL8192EE register and bit-mask map. It gives the driver symbolic names for MAC, PCIe, DMA, protocol, EDCA, beacon, security, power, firmware, baseband, RF, TXAGC, IQK, and wake-on-wireless register addresses and fields used throughout the chip-specific implementation.

## Important APIs/Data Structures
- MAC/system register addresses: `REG_SYS_FUNC_EN`, `REG_APS_FSMCO`, `REG_SYS_CLKR`, `REG_9346CR`, `REG_RF_CTRL`, `REG_MCUFWDL`, interrupt registers, and EFUSE controls.
- PCIe/DMA registers: descriptor base addresses, TXBD/RXBD counts and indexes, HRPWM/HCPWM, DBI backdoor registers, and RX/TX DMA controls.
- Protocol/QoS/beacon/security registers: `REG_RRSR`, `REG_ARFR0/1`, `REG_BCN_CTRL`, `REG_TBTT_PROHIBIT`, EDCA parameter registers, TSF registers, `REG_SECCFG`, CAM-related constants through shared headers, and receive filter masks.
- PHY/RF register names: `RFPGA*`, `ROFDM*`, `RCCK*`, TXAGC registers, IQK registers, RF register offsets such as `RF_CHNLBW`, and mask constants like `MASKDWORD`, `RFREG_OFFSET_MASK`, `MASKBYTE*`.
- Bit definitions for receive configuration, interrupts, security configuration, bandwidth, RF/BB field masks, and wake-on-wireless reasons.

## Control Flow
This header has no executable flow. It drives control flow indirectly by making register operations readable and consistent in `hw.c`, `phy.c`, `rf.c`, `led.c`, and power-sequence macros.

## Dependencies
- Requires basic kernel macros such as `BIT()`.
- Included by all listed RTL8192EE implementation files except `pwrseq.c`.
- Complements constants from `def.h`, `phy.h`, and shared rtlwifi headers.

## Integration Points
- `hw.c` uses MAC, PCIe, DMA, interrupt, security, beacon, EFUSE, and firmware mailbox register definitions.
- `phy.c` uses BB/RF/IQK/TXAGC register definitions and masks for table loading, transmit power, channel switching, and calibration.
- `rf.c` uses RF channel/bandwidth and RF interface masks.
- `led.c` uses GPIO and LED configuration registers.
- `pwrseq.h` duplicates some raw offsets for power sequences rather than using every symbolic name, so this file remains the main reference for imperative register access.

## Risks
- This is a high-blast-radius constants file; a mistaken address or mask can break unrelated subsystems.
- Many definitions are vendor-specific magic values with limited local explanation.
- Similar names and aliases can refer to overlapping addresses, so maintainers must understand hardware context before replacing or deduplicating constants.
- Because the file contains no type checking, misuse of byte/word/dword access width is only caught by hardware behavior.

## Test/Build Signals
- Compilation detects missing names but not semantic correctness of addresses or masks.
- Runtime signals appear as failures in the consumers: initialization errors in `hw.c`, table/configuration failures in `phy.c`, RF bandwidth problems in `rf.c`, or LED misbehavior in `led.c`.
