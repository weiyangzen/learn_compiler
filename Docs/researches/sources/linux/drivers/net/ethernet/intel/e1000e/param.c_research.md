# Research: sources/linux/drivers/net/ethernet/intel/e1000e/param.c

## Purpose

`param.c` defines and validates e1000e module parameters, then applies the selected per-adapter options to `struct e1000_adapter`. It centralizes user-configurable interrupt delays, interrupt mode, interrupt throttle rate, PHY smart power down, Kumeran lock-loss workaround, NVM write protection, CRC stripping, and the global receive copybreak threshold.

The file runs during probe through `e1000e_check_options()` and translates module parameter arrays into concrete adapter fields and flags.

## Important APIs/Data Structures

- `E1000_MAX_NIC` limits per-board parameter arrays to 32 managed adapters plus the unset initializer range.
- `copybreak` is a global unsigned module parameter defaulting to `COPYBREAK_DEFAULT` and used by receive code to copy small packets into fresh SKBs.
- `E1000_PARAM(X, desc)` defines a static integer array, count variable, `module_param_array_named`, and module description for each per-board option.
- Module parameters: `TxIntDelay`, `TxAbsIntDelay`, `RxIntDelay`, `RxAbsIntDelay`, `InterruptThrottleRate`, `IntMode`, `SmartPowerDownEnable`, `KumeranLockLoss`, `WriteProtectNVM`, and `CrcStripping`.
- `struct e1000_option` describes validation type (`enable_option`, `range_option`, or `list_option`), name, error message, default, and range/list metadata.
- `e1000_validate_option()` checks one supplied value against an option descriptor, emits device log messages, and falls back to the option default on invalid input.
- `e1000e_check_options(struct e1000_adapter *adapter)` is the exported application function used by probe.

## Control Flow

At module load, Linux module-parameter parsing fills the static arrays and count variables. During `e1000_probe()`, after adapter flags are initialized from the board info table and before software/hardware initialization completes, `e1000e_check_options()` is called for the adapter's board number.

For each option, `e1000e_check_options()` builds a local `struct e1000_option`, checks whether the module supplied a value for this board index, validates the value when present, and otherwise applies the default. Validated values are written to adapter fields such as `tx_int_delay`, `tx_abs_int_delay`, `rx_int_delay`, `rx_abs_int_delay`, `itr`, `itr_setting`, and `int_mode`, or to flags such as `FLAG_SMART_POWER_DOWN`, `FLAG2_CRC_STRIPPING`, `FLAG2_DFLT_CRC_STRIPPING`, and `FLAG_READ_ONLY_NVM`.

Interrupt throttle handling has special modes. Values above 4 are range-validated as fixed interrupts/sec. Value 0 disables throttling, value 1 selects dynamic mode and starts at 20000 interrupts/sec, value 2 is treated as invalid and reset to default, value 3 selects dynamic conservative mode and starts at 20000, and value 4 selects a simplified 2000-8000 interrupt mode.

Interrupt mode handling depends on `CONFIG_PCI_MSI` and device flags. With MSI support, the default and maximum are MSI-X when the adapter has `FLAG_HAS_MSIX`, otherwise MSI; without MSI support, only legacy mode is valid. Invalid or unsupported requested modes are demoted by validation and later interrupt setup can fall back further.

Some defaults are hardware-sensitive. Rx interrupt delay and Rx absolute delay switch to burst defaults when `FLAG2_DMA_BURST` is set. Smart power down only sets `FLAG_SMART_POWER_DOWN` if `FLAG_HAS_SMART_POWER_DOWN` is also present. Kumeran lock-loss is applied only to `e1000_ich8lan` through `e1000e_set_kmrn_lock_loss_workaround_ich8lan()`. Write-protect NVM only affects ICH-family adapters.

## Dependencies

- Linux module, netdevice, and PCI headers provide module parameter and device logging APIs.
- `e1000.h` supplies `struct e1000_adapter`, `struct e1000_hw`, MAC type constants, interrupt mode constants, and flags such as `FLAG2_DMA_BURST`, `FLAG_HAS_MSIX`, `FLAG_HAS_SMART_POWER_DOWN`, `FLAG_IS_ICH`, `FLAG_READ_ONLY_NVM`, and CRC-stripping flags.
- `CONFIG_PCI_MSI` controls whether MSI/MSI-X defaults and range limits are compiled in.
- The Kumeran workaround path depends on `e1000e_set_kmrn_lock_loss_workaround_ich8lan()`.

## Integration Points

- `netdev.c` calls `e1000e_check_options(adapter)` during probe before ring allocation and hardware initialization depend on interrupt, NVM, and feature flags.
- Interrupt configuration later consumes `adapter->int_mode`, `adapter->itr`, `adapter->itr_setting`, and delay fields to configure IRQ type, `ITR`/`EITR`, `TIDV`, `TADV`, `RDTR`, and `RADV`.
- Receive cleanup in `netdev.c` consumes the global `copybreak` value for normal, packet-split, and jumbo receive paths.
- MTU/feature logic and Rx configuration consume CRC-stripping flags set here; jumbo frame support on newer PCH parts rejects CRC-retaining configurations.
- NVM write-protect policy is represented by `FLAG_READ_ONLY_NVM`, which hardware-family code can enforce by write-protecting ICH NVM.

## Risks

- Parameter arrays are indexed by probe order (`adapter->bd_number`), not by persistent PCI identity. Multi-adapter systems can receive unexpected settings if probe order changes.
- `E1000_MAX_NIC` bounds only option lookup. A board number at or above the limit logs a warning and defaults all values.
- The `IntMode` option dynamically allocates `opt.err` under `CONFIG_PCI_MSI`; allocation failure causes early return from `e1000e_check_options()`, leaving later options unapplied.
- `copybreak` is global and writable via module parameter permissions; extreme values can affect receive allocation/copy behavior across all adapters.
- Some options are validated but silently ineffective on unsupported hardware, such as smart power down without `FLAG_HAS_SMART_POWER_DOWN` or write-protect on non-ICH devices.
- Disabling NVM write protection is explicitly dangerous because persistent NVM corruption can make hardware unusable or fail checksum validation.

## Test/Build Signals

- Build signals: compile with and without `CONFIG_PCI_MSI` to cover both interrupt-mode option shapes and ensure `kstrdup`/`kfree` handling is valid.
- Probe-log tests should verify valid supplied values emit expected device messages and invalid values fall back to documented defaults.
- Multi-NIC tests should pass comma-separated module parameter arrays and confirm board-indexed settings map to the expected adapters.
- Runtime traffic tests should compare interrupt rates and latency under fixed ITR, dynamic ITR, dynamic conservative ITR, simplified mode, and disabled throttling.
- Receive tests should vary `copybreak` and confirm small-packet copy behavior does not break GRO/checksum/VLAN handling.
- Hardware-feature tests should confirm CRC stripping defaults, RXFCS toggling, jumbo MTU restrictions, ICH NVM read-only flagging, and Kumeran workaround application on supported MAC types.
