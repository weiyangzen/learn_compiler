# Research: sources/linux/include/xen/hvc-console.h

## Purpose
This header declares Xen HVC console resume and raw console output helpers, with stubs when Xen HVC support is disabled.

## Important APIs/Data Structures
It exports `xenboot_console`. With `CONFIG_HVC_XEN`, it declares `xen_console_resume`, `xen_raw_console_write`, and printf-style `xen_raw_printk`. Without that config, those functions are inline no-ops.

## Control Flow
Boot or panic paths can write raw strings through the Xen console and resume code can call `xen_console_resume` after suspend/migration. In non-HVC builds, the same calls compile away.

## Dependencies
The header references `struct console` and uses the `__printf` attribute, relying on including code or kernel headers for those definitions. Runtime functionality depends on the Xen HVC console driver.

## Integration Points
It integrates early boot console registration, hvc console resume, and low-level Xen console output used before normal console infrastructure is fully available.

## Risks
The no-op stubs can silently drop output when `CONFIG_HVC_XEN` is disabled. Raw console printing may be used in sensitive contexts, so implementations must avoid sleeping or complex locking. Format-string checking depends on the `__printf` attribute being visible.

## Test/Build Signals
Build signals include compiling with and without `CONFIG_HVC_XEN`. Runtime signals include early Xen boot console output, raw printk output during debugging, and console operation after resume.
