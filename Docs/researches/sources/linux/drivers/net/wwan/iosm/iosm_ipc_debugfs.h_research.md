# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_debugfs.h

## Purpose
`iosm_ipc_debugfs.h` exposes IOSM debugfs initialization APIs when WWAN debugfs is enabled and provides inline no-op stubs when it is disabled.

## Important APIs and Data Structures
The API surface is `ipc_debugfs_init(struct iosm_imem *ipc_imem)` and `ipc_debugfs_deinit(struct iosm_imem *ipc_imem)`. Under `CONFIG_WWAN_DEBUGFS`, they are external declarations. Otherwise, both become empty static inline functions.

## Control Flow
The header's conditional compilation controls runtime behavior at build time. Callers can invoke debugfs init/deinit unconditionally; in non-debugfs builds, the calls compile away.

## Dependencies
It depends on the `CONFIG_WWAN_DEBUGFS` Kconfig symbol and on `struct iosm_imem` being visible to callers. The implementation file includes IOSM memory and trace headers, but the non-debugfs stub path avoids those dependencies.

## Integration Points
The IOSM Makefile adds `iosm_ipc_debugfs.o` only under `CONFIG_WWAN_DEBUGFS`, matching this header's declarations. This pattern lets core IOSM init/cleanup code call debugfs hooks without local `#ifdef` blocks.

## Risks
The no-op stubs hide missing debugfs behavior in non-debugfs builds by design. Any caller expecting side effects such as trace initialization must be prepared for those effects to be absent. Signature changes must be applied to both declarations and stubs.

## Test/Build Signals
Build validation should compile IOSM with `CONFIG_WWAN_DEBUGFS=y` to link the real implementation and with `CONFIG_WWAN_DEBUGFS=n` to verify the inline stubs satisfy callers. Runtime validation for the enabled build should pair with `iosm_ipc_debugfs.c` tests.
