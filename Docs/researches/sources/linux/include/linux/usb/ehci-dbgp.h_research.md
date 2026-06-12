# Research: sources/linux/include/linux/usb/ehci-dbgp.h

## Purpose
This header defines EHCI debug-port registers and declarations for early USB debug console integration.

## Important APIs/Data Structures
`struct ehci_dbg_port` maps debug-port control, PID, data, and address registers. Macros decode owner/enabled/done/in-use/error/go/direction/length bits and endpoint address encoding. Optional APIs include early debug console init and EHCI/Xen debug startup/reset hooks.

## Control Flow
Depending on `CONFIG_EARLY_PRINTK_DBGP` and `CONFIG_XEN_DOM0`, reset/startup calls dispatch to debug-port implementations, Xen hooks, or inline stubs.

## Dependencies
It includes console and type headers and forward declares `struct usb_hcd`.

## Integration Points
EHCI host drivers and early printk/debug console code use this for low-level diagnostics before normal consoles are available.

## Risks
Debug-port ownership and reset sequencing can interfere with normal EHCI initialization. Stubs return sentinel values that callers must interpret correctly.

## Test/Build Signals
Signals include builds with early debug print and Xen Dom0 configs, boot-time debug console output, and EHCI reset/startup behavior.
