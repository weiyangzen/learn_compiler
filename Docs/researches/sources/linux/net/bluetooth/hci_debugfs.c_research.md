# Research: sources/linux/net/bluetooth/hci_debugfs.c

## Purpose

`hci_debugfs.c` creates debugfs views and controlled debug knobs for Bluetooth HCI devices and connections. It exposes controller features, addresses, lists, keys, security settings, LE/BR/EDR timing parameters, quirks, diagnostic mode, DUT mode, and per-connection debug directories when `CONFIG_BT_DEBUGFS` is enabled.

## Important APIs and Data Structures

- Public creation entry points are `hci_debugfs_create_common()`, `hci_debugfs_create_bredr()`, `hci_debugfs_create_le()`, `hci_debugfs_create_conn()`, and `hci_debugfs_create_basic()`.
- Reusable macros define common file patterns: `DEFINE_QUIRK_ATTRIBUTE()` for writable quirk flags and `DEFINE_INFO_ATTRIBUTE()` for string-backed hardware/firmware info.
- Read-only seq-file views include features, device ID, accept/reject lists, blocked keys, UUIDs, remote OOB data, inquiry cache, link keys, device class, LE identity, random/static addresses, white/resolving lists, IRKs, and LTKs.
- Writable numeric attributes use `DEFINE_DEBUGFS_ATTRIBUTE()` for connection-info age, BR/EDR auto-accept delay, minimum encryption key size, idle/sniff intervals, RPA timeout, LE connection intervals, supervision timeout, advertising intervals/channel map, LE key sizes, and authenticated payload timeout.
- Boolean file operations cover `use_debug_keys`, `sc_only_mode`, `ssp_debug_mode`, `force_bredr_smp`, `force_static_address`, `force_no_mitm`, `dut_mode`, `vendor_diag`, and generated quirk files.

## Control Flow

The create functions are capability-gated. `hci_debugfs_create_common()` installs files shared by all controllers and conditionally exposes debug-key, secure-connections-only, hardware-info, and firmware-info files. `hci_debugfs_create_bredr()` adds BR/EDR inquiry, link-key, class, voice, forced SMP, SSP, encryption, auto-accept, idle, and sniff controls depending on controller features. `hci_debugfs_create_le()` adds LE identity/address/list/key/timing/advertising/security controls and quirk toggles. `hci_debugfs_create_basic()` adds DUT and vendor diagnostic controls. `hci_debugfs_create_conn()` creates a per-handle directory below the device debugfs directory.

Show handlers lock `hdev` or use RCU where the underlying lists are RCU-protected, format current controller state, and return through seq-file helpers. Set handlers validate value ranges and relationships, such as minimum age not exceeding maximum age, LE min interval not exceeding max interval, legal key-size bounds, RPA timeout limits, sniff interval parity, and powered-state restrictions for static address forcing. Boolean write handlers parse userspace input, update HCI flags, or call specific controller/SMP operations.

DUT mode writes require an up controller, serialize through the HCI request lock, issue Enable DUT Mode or Reset, then toggle the local flag. Vendor diagnostic writes optionally defer hardware programming for non-persistent diagnostic quirks when the controller is down or in user-channel mode; otherwise they call the driver `set_diag` hook under command serialization.

## Dependencies

The file depends on Linux debugfs, seq-file/show helpers, file operations, userspace copy/parsing helpers, and `kstrto*` conversion routines. Bluetooth dependencies are HCI core structures and flags, SMP forced BR/EDR behavior, controller capability predicates, HCI command-sync helpers, and the debugfs prototypes in `hci_debugfs.h`.

## Integration Points

`hci_core.c` creates each device debugfs root and calls these creation entry points during controller initialization through the HCI debugfs interface. The exposed fields are mostly members of `struct hci_dev`, with per-connection directories tied to `struct hci_conn`. Some writes feed into live controller behavior through HCI commands, driver diagnostic callbacks, or SMP policy changes; others only tune defaults that later connection, advertising, discovery, or security paths consume.

## Risks

Debugfs exposes sensitive pairing material such as link keys, LTKs, IRKs, and OOB data, so file permissions and debugfs build gating matter. Writable debug knobs can weaken security or alter controller behavior, especially forced no-MITM, forced BR/EDR SMP, debug/static address controls, and quirk toggles. Range validation must preserve Bluetooth timing and key-size constraints. Writes that run HCI commands must avoid racing power transitions and user-channel ownership. Show handlers must lock or use RCU consistently while walking mutable lists.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_BT_DEBUGFS=y` and absence from builds where the header provides stubs. Runtime signals include expected files appearing only for supported controller capabilities, correct permissions, valid range rejection with `-EINVAL`, busy/already-state errors for powered or unchanged toggles, successful DUT/vendor diagnostic command behavior, stable reads while keys/lists/connections change, and debugfs directories being removed on connection and device teardown.
