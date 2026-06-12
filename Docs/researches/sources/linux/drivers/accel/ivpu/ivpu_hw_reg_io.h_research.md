# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_reg_io.h

## Purpose
Provides the IVPU driver's shared MMIO read/write/poll wrapper layer plus field-manipulation macros used throughout low-level hardware code.

## Important APIs/Data Structures
- Access macros: `REGB_RD32/64`, `REGB_WR32/64`, `REGV_RD32/64`, `REGV_WR32/64`, `REGV_WR32I`.
- Bitfield helpers: `REG_FLD`, `REG_GET_FLD`, `REG_SET_FLD`, `REG_CLR_FLD`, `REG_SET_FLD_NUM`, `REG_TEST_FLD`, `REG_TEST_FLD_NUM`.
- Poll helpers: `REGB_POLL_FLD` and `REGV_POLL_FLD`.
- Inline functions implement `ivpu_hw_reg_poll_fld`, `ivpu_hw_reg_rd32/64`, `ivpu_hw_reg_wr32/64`, and indexed writes.
- `extern struct fault_attr ivpu_hw_failure` ties in fault injection.
- Constants `REG_POLL_SLEEP_US` and `REG_IO_ERROR` shape polling and error handling.

## Control Flow
This file is heavily involved in runtime control flow:
1. Low-level code uses wrapper macros instead of raw `readl`/`writel`.
2. Poll helpers repeatedly read registers until a masked field matches an expected value or times out.
3. Optional fault injection can force polling failures for test coverage.
4. Debug logging traces every access when register debugging is enabled.

## Dependencies
- Includes `bitfield.h`, `fault-inject.h`, `io.h`, `iopoll.h`, and `ivpu_drv.h`.
- Consumed by `ivpu_hw.c`, `ivpu_hw_btrs.c`, and `ivpu_hw_ip.c`.

## Integration Points
- This is the common glue between register definition headers and actual hardware-control logic.
- The fault-injection hook integrates with debugfs/config-driven test modes in the hardware layer.

## Risks
- Almost every low-level register operation goes through these helpers, so semantic changes have wide blast radius.
- Debug stringification and macro indirection make the layer convenient but can obscure incorrect register selection until runtime.

## Test/Build Signals
- Build signal is broad because register-heavy code compiles against these macros.
- Runtime signals include successful poll completion, coherent debug traces, and intentional timeout injection when fault tests are enabled.
