# Research: sources/linux/arch/mips/sibyte/swarm/rtc_xicor1241.c

## Purpose
Implements a board-specific RTC backend in `sources/linux/arch/mips/sibyte/swarm/rtc_xicor1241.c` by translating between Linux time values and the register protocol of the attached hardware clock.

## Important APIs/Data Structures
- function `xicor_read()` calling `__raw_readq, SMB_CSR, __raw_writeq`
- function `xicor_write()` calling `__raw_readq, SMB_CSR, __raw_writeq`
- function `xicor_set_time()` calling `rtc_time64_to_tm, spin_lock_irqsave, xicor_write`
- function `xicor_get_time()` calling `spin_lock_irqsave, xicor_read, spin_unlock_irqrestore`
- function `xicor_probe()` calling `xicor_read`
- macro `X1241REG_SR_BAT`
- macro `X1241REG_SR_RWEL`
- macro `X1241REG_SR_WEL`
- macro `X1241REG_SR_RTCF`
- macro `X1241REG_BL_BP2`

## Control Flow
- Top-level execution visible in this file follows the function order: `xicor_read()` -> `__raw_readq, SMB_CSR, __raw_writeq, V_SMB_ADDR`; `xicor_write()` -> `__raw_readq, SMB_CSR, __raw_writeq, V_SMB_ADDR`; `xicor_set_time()` -> `rtc_time64_to_tm, spin_lock_irqsave, xicor_write, bin2bcd`; `xicor_get_time()` -> `spin_lock_irqsave, xicor_read, spin_unlock_irqrestore, bcd2bin`; `xicor_probe()` -> `xicor_read`.

## Dependencies
- Included headers: `linux/bcd.h`, `linux/types.h`, `linux/time.h`, `asm/time.h`, `asm/addrspace.h`, `asm/io.h`, `asm/sibyte/sb1250.h`, `asm/sibyte/sb1250_regs.h`, `asm/sibyte/sb1250_smbus.h`.
- Subsystem dependencies are visible through calls such as `__raw_readq`, `__raw_writeq`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
