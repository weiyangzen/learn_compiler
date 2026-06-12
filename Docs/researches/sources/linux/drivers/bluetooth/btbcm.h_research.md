# Research: sources/linux/drivers/bluetooth/btbcm.h

## Purpose
`btbcm.h` declares Broadcom Bluetooth helper protocol structures, clock constants, and the public helper API used by Broadcom-capable transport drivers. It also provides stub inline fallbacks when `CONFIG_BT_BCM` is disabled.

## Important APIs/data structures
- Clock constants:
  - `BCM_UART_CLOCK_48MHZ`
  - `BCM_UART_CLOCK_24MHZ`
- Packed vendor-command payload structures:
  - `struct bcm_update_uart_baud_rate`
  - `struct bcm_write_uart_clock_setting`
  - `struct bcm_set_sleep_mode`
  - `struct bcm_set_pcm_int_params`
  - `struct bcm_set_pcm_format_params`
- Public function declarations:
  - `btbcm_check_bdaddr()`
  - `btbcm_set_bdaddr()`
  - `btbcm_patchram()`
  - `btbcm_read_pcm_int_params()`
  - `btbcm_write_pcm_int_params()`
  - `btbcm_setup_patchram()`
  - `btbcm_setup_apple()`
  - `btbcm_initialize()`
  - `btbcm_finalize()`
- Disabled-config inline stubs return `-EOPNOTSUPP` for command helpers and `0` for setup/initialize/finalize no-op helpers.

## Control flow
- The header itself has no runtime flow, but it bifurcates behavior at compile time:
  - when `CONFIG_BT_BCM` is enabled, callers link against the real implementations in `btbcm.c`;
  - otherwise, callers still compile via inline stubs and can handle unsupported-operation returns gracefully.
- This pattern lets transport drivers depend on Broadcom helpers without sprinkling their own `#ifdef CONFIG_BT_BCM` guards around every call site.

## Dependencies
- Requires Bluetooth core types such as `struct hci_dev`, `bdaddr_t`, and `struct firmware` from including translation units.
- Depends on `CONFIG_BT_BCM` for real implementation availability.

## Integration points
- Shared contract between `btbcm.c` and any Broadcom-aware USB/UART transport driver.
- The packed command structs encode the exact vendor HCI payload layouts used by transport setup code and by `btbcm.c` helper functions.
- Stub definitions preserve source compatibility across kernel configurations.

## Risks
- Packed payload structures must stay byte-exact with Broadcom vendor command expectations; field changes would break protocol compatibility.
- The disabled-config stubs intentionally return success for some setup paths; callers must understand that “no-op success” means “feature absent,” not “firmware loaded.”
- Since the header relies on transitive type visibility, incorrect include ordering in consumers could surface compile errors.

## Test/build signals
- Build signal is the presence or absence of `CONFIG_BT_BCM`, which switches between declarations and inline stubs.
- Link-time success for Broadcom transport drivers verifies that helper symbols are available when enabled.
- Runtime behavior differences between real helpers and `-EOPNOTSUPP` stubs are the key operational validation signal.
