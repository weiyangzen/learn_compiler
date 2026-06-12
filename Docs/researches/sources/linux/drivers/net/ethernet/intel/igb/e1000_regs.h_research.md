# Research: sources/linux/drivers/net/ethernet/intel/igb/e1000_regs.h

## Purpose

`e1000_regs.h` defines the memory-mapped register addresses and register-access macros used by the igb hardware code. It is the driver-local map for control/status, NVM, PHY/MDI/I2C, interrupts, TX/RX queues, statistics, filtering, RSS, virtualization, thermal, EEE, OS2BMC, and i210 flash/iNVM registers.

## Important APIs/Data Structures

- Declares `struct e1000_hw` and `u32 igb_rd32(struct e1000_hw *hw, u32 reg)`.
- Access macros: `wr32(reg, val)`, `rd32(reg)`, `wrfl()`, `array_wr32(reg, offset, value)`, and `array_rd32(reg, offset)`.
- Queue register macros map queue index to the proper low/high register blocks: `E1000_RDBAL`, `E1000_RDBAH`, `E1000_RDLEN`, `E1000_RDH`, `E1000_RDT`, `E1000_RXDCTL`, `E1000_TDBAL`, `E1000_TDBAH`, `E1000_TDLEN`, `E1000_TDH`, `E1000_TDT`, `E1000_TXDCTL`, and related controls.
- Filter/RSS/VT macros include `E1000_ETQF`, `E1000_RETA`, `E1000_RSSRK`, `E1000_VLVF`, `E1000_P2VMAILBOX`, and similar array-style register helpers.

## Control Flow

- The header has no high-level control flow, but `wr32` includes runtime protection: it reads `hw->hw_addr` with `READ_ONCE` and skips `writel` if `E1000_REMOVED(hw_addr)` is true.
- `wrfl()` forces a posted-write flush by reading `E1000_STATUS`.
- Queue register macros branch on queue index because earlier queues live in `0x100`-spaced blocks and later queues in `0x40`-spaced blocks.

## Dependencies

- Requires Linux MMIO helpers such as `writel`, `READ_ONCE`, and `unlikely`.
- Assumes each call site has a local variable named `hw`, because `wr32`, `rd32`, and `wrfl` expand against that identifier.
- Constants are consumed throughout the requested files: NVM code uses `E1000_EECD/EERD/EEWR`, PHY code uses `E1000_MDIC/I2CCMD`, ethtool uses most register groups, and hwmon uses thermal sensor registers.

## Integration Points

- `igb_rd32` is the centralized read primitive implemented outside this header.
- Hardware diagnostics in `igb_ethtool.c` depend on the register map for dumps and pattern tests.
- NVM, PHY, RSS, filters, EEE, PTP, queue configuration, and thermal code all share this map, making it a central integration contract.

## Risks

- `wr32`/`rd32` macro dependence on a local `hw` variable can produce confusing build failures or accidental access to the wrong object if used carelessly.
- Duplicate-looking definitions appear for `E1000_RXPBS`, `E1000_GOTCH`, and `E1000_THSTAT`; same-value duplicates may compile but are maintenance hazards if later edited inconsistently.
- Register offset mistakes are high-impact because ethtool tests and runtime configuration can write hardware state directly.
- `E1000_REMOVED(h)` treats a null mapped base as removed; callers must maintain `hw->hw_addr` correctly during hot-unplug and teardown.

## Test/Build Signals

- Compile success across the driver catches macro syntax and duplicate-definition warnings depending on compiler flags.
- Runtime signals include safe behavior during PCI removal, correct ethtool register dumps, stable queue programming, successful RSS/filter setup, and functional NVM/PHY accesses.
- Hardware self-tests in `igb_ethtool.c` are a direct signal that register offsets and masks still align with hardware.
