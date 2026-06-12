# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.h

## Purpose
This header defines shared RTL8192D PHY constants, enums, locking helpers, and PHY/RF helper prototypes.

## Important APIs/Data Structures
Constants cover target channel counts, calibration curve count, RX index mapping, IQK register counts, and tolerance values. Enums describe baseband configuration type and RF content file selector. Inline helpers manage CCK/page-A locking and PCI RF locking. Prototypes expose RF register access, BB/RF register-definition setup, TX power, RF environment, IQK support, IO commands, MAC/PHY mode configuration, channel grouping, and RF page coexistence.

## Control Flow
Inline locking helpers conditionally acquire locks depending on interface type and interface index. The rest of the header is declarative.

## Dependencies
The header expects rtlwifi types and lock fields in `struct rtl_priv`. It uses `INTF_USB`, `INTF_PCI`, spinlock APIs, and RF path enums from surrounding rtlwifi definitions.

## Integration Points
`dm_common.c` uses CCK/page-A lock helpers and IQK channel mapping. `hw_common.c` uses MAC/PHY configuration and channel grouping. `rtl8192de/hw.c` and PCI PHY code include these declarations during hardware initialization and calibration.

## Risks
The header intentionally repeats declarations for inline lock helpers to avoid sparse context imbalance warnings; refactoring could reintroduce static-analysis noise or locking mismatches. `RT_CANNOT_IO(hw)` is currently hardwired false, so code relying on it will not block IO.

## Test/Build Signals
Compilation with sparse is the main signal for the context-balance helpers. Runtime signals are correct locking behavior around shared RF/CCK register access in dual-interface modes.
