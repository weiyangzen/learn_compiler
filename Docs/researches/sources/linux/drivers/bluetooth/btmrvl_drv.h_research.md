# Research: sources/linux/drivers/bluetooth/btmrvl_drv.h

## Purpose
`btmrvl_drv.h` is the shared Marvell Bluetooth driver header. It defines the driver’s common constants, core state structures, vendor command/event IDs, power-save and host-sleep state values, and public function declarations used across Marvell transport and support code.

## Important APIs/data structures
- Core runtime structures:
  - `struct btmrvl_thread`
  - `struct btmrvl_device`
  - `struct btmrvl_adapter`
  - `struct btmrvl_private`
- Firmware-dump helpers:
  - `struct memory_type_mapping`
  - constants `FW_DUMP_HOST_READY`, `FW_DUMP_DONE`, `FW_DUMP_READ_DONE`
- Event structure:
  - `struct btmrvl_event`
- Key command/event constants:
  - commands such as `BT_CMD_AUTO_SLEEP_MODE`, `BT_CMD_HOST_SLEEP_CONFIG`, `BT_CMD_MODULE_CFG_REQ`, `BT_CMD_LOAD_CONFIG_DATA`
  - event codes such as `BT_EVENT_AUTO_SLEEP_MODE`, `BT_EVENT_HOST_SLEEP_ENABLE`, `BT_EVENT_POWER_STATE`
- State constants:
  - `PS_SLEEP`, `PS_AWAKE`
  - `HS_ACTIVATED`, `HS_DEACTIVATED`
  - `BT_PS_ENABLE`, `BT_PS_DISABLE`, `BT_PS_SLEEP`
- Public functions declared for the implementation:
  - registration/removal, interrupt handling, event parsing, module config, power-save, host-sleep, and debugfs lifecycle.

## Control flow
- This header defines the state model used by `btmrvl_main.c` and `btmrvl_debugfs.c`.
- `struct btmrvl_private` is the transport-facing object. It bundles:
  - device-visible control flags in `btmrvl_dev`,
  - software queueing and sleep state in `adapter`,
  - the main kthread and hardware callback function pointers,
  - optional debugfs storage and removal state.
- Command/event constants here are consumed by the main implementation to serialize vendor HCI messages and decode firmware responses.
- The function declarations expose a clear split:
  - transport-independent driver logic in `btmrvl_main.c`,
  - optional debugfs surface in `btmrvl_debugfs.c`.

## Dependencies
- Bluetooth core types and sk_buff infrastructure.
- Kernel thread, waitqueue, interrupt, PM, OF/platform, and memory-allocation APIs.
- Transport-specific code supplies the hardware callback implementations referenced in `struct btmrvl_private`.

## Integration points
- Included by [`btmrvl_main.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_main.c:1) and [`btmrvl_debugfs.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_debugfs.c:1).
- Intended to be shared with Marvell transport backends such as SDIO, as shown by the callback-oriented design of `struct btmrvl_private`.
- The HCI device lifecycle and debugfs hooks declared here are the boundary exposed to the rest of the driver stack.

## Risks
- `struct btmrvl_private` mixes transport callbacks, power-management state, thread coordination, and HCI ownership, so changes in one area can ripple across all Marvell backends.
- Many fields are simple `u8` flags without stronger typing or locking guarantees; callers must enforce correct ordering externally.
- Command/event IDs are hard-coded vendor protocol values. Any firmware variation or transport wrapper difference requires coordinated updates in all consumers.
- The header exposes several power-management fields that are mutated concurrently by interrupt, thread, and teardown paths, so misuse by a transport backend could create subtle races.

## Test/build signals
- Build signal: this header must remain consistent across Marvell source files and transport backends.
- Runtime validation signals:
  - correct event decoding in `btmrvl_process_event()`,
  - correct wake/sleep behavior driven by `ps_state`, `hs_state`, and `wakeup_tries`,
  - successful HCI registration/removal using the declared helpers.
- Conditional build signal: `CONFIG_DEBUG_FS` must correctly gate the debugfs declarations and implementation.
