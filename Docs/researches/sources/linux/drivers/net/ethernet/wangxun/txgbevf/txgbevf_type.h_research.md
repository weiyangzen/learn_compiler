# Research: sources/linux/drivers/net/ethernet/wangxun/txgbevf/txgbevf_type.h

## Purpose
This header defines the TXGBE VF PCI device IDs and default queue, interrupt, descriptor, RSS, and work-limit constants.

## Important APIs/Data Structures
- Device IDs: `TXGBEVF_DEV_ID_SP1000`, `TXGBEVF_DEV_ID_WX1820`, and Amber Lite VF IDs.
- Capacity limits: `TXGBEVF_MAX_MSIX_VECTORS`, `TXGBEVF_MAX_RSS_NUM`, `TXGBEVF_MAX_RX_QUEUES`, and `TXGBEVF_MAX_TX_QUEUES`.
- Defaults: `TXGBEVF_DEFAULT_TXD`, `TXGBEVF_DEFAULT_RXD`, `TXGBEVF_DEFAULT_TX_WORK`, and `TXGBEVF_DEFAULT_RX_WORK`.

## Control Flow
The header has no executable control flow. `txgbevf_main.c` uses these constants during PCI ID matching, queue allocation, interrupt setup, and ring/work default initialization.

## Dependencies
- Standard C preprocessor include guards only; it has no direct Linux header includes.

## Integration Points
- Included by the TXGBE VF main driver.
- Device IDs must match the PF/SR-IOV hardware IDs exposed by WangXun adapters.

## Risks
- Wrong IDs prevent VF PCI binding.
- Queue and vector limits constrain netdev allocation and RSS scaling; increasing them requires matching shared `libwx` and hardware capability support.

## Test/Build Signals
- Compile success verifies macro availability to the VF driver.
- Runtime validation is PCI match success and correct queue/vector sizing during probe.
