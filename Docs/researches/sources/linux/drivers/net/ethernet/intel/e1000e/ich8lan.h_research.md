# Research: sources/linux/drivers/net/ethernet/intel/e1000e/ich8lan.h

## Purpose

`ich8lan.h` defines the register offsets, bit masks, PHY register addresses, constants, and exported function prototypes needed by the ICH8/PCH LAN implementation. It is the compact hardware contract for `ich8lan.c` and for other e1000e driver code that needs to invoke ICH/PCH-specific workarounds or power/NVM helpers.

## Important APIs and Data Structures

- Flash definitions include `ICH_FLASH_*` offsets, command timeouts, cycle types, linear address masks, sector sizing, and flash bank sizing helpers.
- Firmware/manageability definitions include `E1000_ICH_FWSM_*`, `E1000_H2ME_*`, `E1000_FWSM_*`, and `E1000_EXFWSM_DPG_EXIT_DONE`.
- Receive-address constants include `E1000_SHRAL_PCH_LPT`, `E1000_SHRAH_PCH_LPT`, `E1000_ICH_RAR_ENTRIES`, `E1000_PCH2_RAR_ENTRIES`, and `E1000_PCH_LPT_RAR_ENTRIES`.
- PHY register macros include `PHY_REG`, BM wake registers, HV registers, Kumeran/K1 controls, EMI addresses, EEE registers, ULP config, SMBus address controls, OEM bits, LPI controls, and Rapid Start support registers.
- Public prototypes expose `e1000e_write_protect_nvm_ich8lan`, suspend/resume workarounds, K1 configuration, RX address copy to PHY, jumbo workaround, EMI read/write, EEE setup, and ULP enable.

## Control Flow

This header has no executable control flow. Its constants drive control decisions in `ich8lan.c`: MAC generation gates, flash cycle selection, valid NVM-bank detection, PHY wake register programming, ULP entry/exit, EEE advertisement/ability reads, LTR programming, and PCH shared RAR indexing.

The prototypes define callable entry points for other e1000e paths. Those functions generally require a fully initialized `struct e1000_hw`; several require the caller to hold the PHY semaphore or be in a suspend/resume/reset context as documented by their implementations.

## Dependencies

The file assumes `e1000.h` or equivalent driver headers have already defined `struct e1000_hw`, integer typedefs such as `s32`, `u16`, and `u32`, base PHY constants such as `BM_PHY_REG`, `BM_PORT_CTRL_PAGE`, `BM_WUC_PAGE`, `MAX_PHY_REG_ADDRESS`, common LED constants, PCIe no-snoop constants, and other e1000 register/mask definitions.

## Integration Points

- Included by e1000e implementation files that need ICH/PCH-specific constants or exported helpers.
- Provides the register definitions consumed by `ich8lan.c` for flash/NVM, ULP, EEE, K1, SMBus, OEM bits, wake filters, PHY stats, LTR, and shared receive-address programming.
- Public function declarations allow power management, Wake-on-LAN, jumbo frame setup, and NVM protection paths outside `ich8lan.c` to call the family-specific routines.

## Risks

- Bit masks encode hardware ABI. Incorrect values can silently corrupt flash access, PHY configuration, wake filtering, or power management.
- Some constants differ by generation, especially SPT and later flash access and LPT/PCH shared RAR behavior. Reusing a mask on the wrong generation can break hardware initialization.
- Header-only changes may compile but fail only on specific silicon revisions.
- Function prototypes must stay synchronized with `ich8lan.c`; mismatches break builds or hide ABI drift within the driver.

## Test and Build Signals

- Primary build signal is clean compilation of `ich8lan.c` and other e1000e files including this header.
- Runtime signals are indirect: successful NVM access, PHY reset, ULP/EEE transitions, LED behavior, wake filtering, and suspend/resume on ICH/PCH devices.
- Any change to flash, ULP, EEE, K1, or SHRA constants should be validated on the relevant generation because generic tests may not exercise those paths.
