# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/reg.h

## Purpose

`reg.h` is the RTL8188EE hardware register and bit-mask catalog. It gives the rest of the driver stable symbolic names for MAC, PCIe, DMA, interrupt, security, beacon, EDCA, baseband, AGC, RF, firmware-mailbox, efuse, and wake-on-wireless registers.

## Important APIs/Data Structures

This file has no callable functions or structs. Its public surface is preprocessor constants:

- `REG_*` address constants for system control, firmware download, H2C/C2H mailboxes, DMA rings, TX/RX queues, EDCA, beacon timing, CAM security, GPIO, TSF, and RF/baseband windows.
- Bit masks such as `RCR_*`, `IMR_*`, `HSIMR_*`, `CAM_*`, receive filter bits, security config bits, and wake event bits.
- PHY/RF constants including BB register offsets, AGC register offsets, RF register numbers such as `RF_CHNLBW` and `RF_T_METER`, and `RFREG_OFFSET_MASK`.

## Control Flow

There is no runtime control flow. The driver includes this header and compiles register constants directly into read/write sequences. Control flow is therefore indirect: call sites in `sw.c`, `rf.c`, `trx.c`, and shared 8192C helpers use these constants to select hardware paths.

## Dependencies

The header depends on standard kernel bit macros such as `BIT()` being available through includers. It does not include other local headers itself. It is coupled to the RTL8188EE/92C register layout and to helper functions elsewhere that perform MMIO and BB/RF accesses.

## Integration Points

`sw.c` maps generic rtlwifi register-map keys to these constants inside `rtl88ee_hal_cfg`. `trx.c` uses `REG_PCIE_CTRL_REG` for TX polling. `rf.c` uses RF and TX-AGC constants for RF6052 setup and transmit power programming. Shared firmware and dynamic-management code can depend on compatible 92C register names when operating on this family.

## Risks

The major risk is silent hardware misprogramming: a wrong address or mask compiles cleanly but can break power, DMA, firmware, RX filtering, interrupts, or calibration. Many constants are shared with 92C naming, so compatibility assumptions must be checked before reusing them for a new chip. Since masks are raw values, callers must supply values already sized for the selected field.

## Test/Build Signals

Compile coverage verifies that symbols referenced by C files exist. Runtime signals are successful device probe, firmware download, interrupt recognition, RX/TX traffic, rfkill/power transitions, and absence of register-related warnings. Targeted validation should exercise module load, scan, association, traffic, suspend/resume, and WoW paths on RTL8188EE hardware.
