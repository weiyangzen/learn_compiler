# Research: sources/linux/net/bluetooth/msft.h

## Purpose
`msft.h` declares the Microsoft vendor extension API and provides no-op or unsupported inline fallbacks when `CONFIG_BT_MSFTEXT` is disabled.

## Important APIs/Data Structures
- Feature masks define supported MSFT capability bits for BR/EDR RSSI monitor, LE connection RSSI monitor, LE advertisement RSSI monitor, LE advertisement monitor, curve validity, and concurrent advertisement monitoring.
- Enabled builds export monitor support, register/release, open/close, vendor event, feature query, monitor add/remove, filter enable, suspend/resume, and curve-validity helpers.
- Disabled builds return false, zero, or `-EOPNOTSUPP` and leave lifecycle functions empty.

## Control Flow
This header selects between real external declarations and inline stubs at compile time using `IS_ENABLED(CONFIG_BT_MSFTEXT)`. Callers can invoke MSFT helpers unconditionally while preserving behavior on kernels without MSFT extension support.

## Dependencies
The declarations refer to `struct hci_dev`, `struct hci_request`, `struct adv_monitor`, and `struct sk_buff`, which must be visible from including Bluetooth core headers.

## Integration Points
Used by HCI core, advertisement monitor code, vendor event dispatch, and suspend/resume paths that need to interact with MSFT extension behavior without open-coding config checks.

## Risks
Stub return values affect caller behavior: monitor add/remove and filter enable become hard `-EOPNOTSUPP`, while lifecycle/event functions silently do nothing. The header declares `msft_req_add_set_filter_enable()`, but the listed implementation file does not define it in this snapshot; that mismatch is a likely build/link or dead-declaration signal depending on other project files.

## Test/Build Signals
Build both with and without `CONFIG_BT_MSFTEXT`. Disabled-build tests should confirm callers handle `-EOPNOTSUPP`; enabled builds should verify every declared symbol is defined exactly once.
