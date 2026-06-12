# Research: sources/linux/net/bluetooth/hci_debugfs.h

## Purpose

`hci_debugfs.h` is the small compile-time interface between HCI core code and the Bluetooth HCI debugfs implementation. It declares real debugfs creation functions when `CONFIG_BT_DEBUGFS` is enabled and provides no-op inline stubs otherwise, allowing callers to unconditionally invoke debugfs setup hooks.

## Important APIs and Data Structures

- Real or stubbed device-level entry points: `hci_debugfs_create_common()`, `hci_debugfs_create_bredr()`, `hci_debugfs_create_le()`, and `hci_debugfs_create_basic()`.
- Real or stubbed connection-level entry point: `hci_debugfs_create_conn()`.
- The interface is parameterized by `struct hci_dev *` for controller debugfs files and `struct hci_conn *` for per-connection debugfs directories.
- The only compile-time switch in this header is `IS_ENABLED(CONFIG_BT_DEBUGFS)`.

## Control Flow

When Bluetooth debugfs support is enabled, the header exposes external function declarations implemented by `hci_debugfs.c`. When it is disabled, each function is replaced by an empty static inline body. This keeps HCI core and connection code free of repeated preprocessor guards around debugfs setup calls.

## Dependencies

The header depends on the calling translation units already knowing `struct hci_dev` and `struct hci_conn` through HCI core declarations. Its only direct conditional dependency is the `CONFIG_BT_DEBUGFS` Kconfig symbol via `IS_ENABLED()`.

## Integration Points

`hci_core.c` includes this header to create controller debugfs files as devices are initialized and registered. `hci_conn.c` indirectly relies on the same debugfs facility for per-connection directories and cleanup. `hci_debugfs.c` provides the concrete implementations behind the declarations.

## Risks

The stub path must exactly match the real function signatures so debugfs-disabled builds compile and callers remain type-checked. Because the stubs silently do nothing, callers must not rely on debugfs side effects for functional behavior. Adding new debugfs creation functions requires updating both the enabled declarations and disabled inline stubs.

## Test and Build Signals

Build signals are clean Bluetooth builds with `CONFIG_BT_DEBUGFS` enabled and disabled. In enabled builds, callers should link against `hci_debugfs.c`; in disabled builds, no unresolved symbols should remain and runtime behavior should be unchanged except for absence of HCI debugfs entries.
