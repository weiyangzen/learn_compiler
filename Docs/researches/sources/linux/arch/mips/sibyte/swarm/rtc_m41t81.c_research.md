# Research: sources/linux/arch/mips/sibyte/swarm/rtc_m41t81.c

## Purpose
Implements a board-specific RTC backend in `sources/linux/arch/mips/sibyte/swarm/rtc_m41t81.c` by translating between Linux time values and the register protocol of the attached hardware clock.

## Important APIs/Data Structures
- function `m41t81_read()` calling `__raw_readq, SMB_CSR, __raw_writeq`
- function `m41t81_write()` calling `__raw_readq, SMB_CSR, __raw_writeq`
- function `m41t81_set_time()` calling `rtc_time64_to_tm, spin_lock_irqsave, bin2bcd`
- function `m41t81_get_time()` calling `spin_lock_irqsave, m41t81_read, spin_unlock_irqrestore`
- function `m41t81_probe()` calling `m41t81_read, m41t81_write`
- macro `M41T81REG_SC_ST`
- macro `M41T81REG_HR_CB`
- macro `M41T81REG_HR_CEB`
- macro `M41T81REG_CTL_S`
- macro `M41T81REG_CTL_FT`

## Control Flow
- Top-level execution visible in this file follows the function order: `m41t81_read()` -> `__raw_readq, SMB_CSR, __raw_writeq, V_SMB_ADDR`; `m41t81_write()` -> `__raw_readq, SMB_CSR, __raw_writeq, V_SMB_ADDR`; `m41t81_set_time()` -> `rtc_time64_to_tm, spin_lock_irqsave, bin2bcd, m41t81_write`; `m41t81_get_time()` -> `spin_lock_irqsave, m41t81_read, spin_unlock_irqrestore, bcd2bin`; `m41t81_probe()` -> `m41t81_read, m41t81_write`.

## Dependencies
- Included headers: `linux/bcd.h`, `linux/types.h`, `linux/time.h`, `asm/time.h`, `asm/addrspace.h`, `asm/io.h`, `asm/sibyte/sb1250.h`, `asm/sibyte/sb1250_regs.h`, `asm/sibyte/sb1250_smbus.h`.
- Subsystem dependencies are visible through calls such as `__raw_readq`, `__raw_writeq`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
