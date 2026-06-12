# Research: sources/linux/drivers/usb/host/xhci-ext-caps.h

## Purpose

This header centralizes xHCI extended-capability constants and the inline scanner used to find capabilities in an xHCI MMIO register block. It also defines common xHCI command/status bits and supported-protocol capability field helpers used by port discovery, debugfs, DbC discovery, and vendor capability handling.

## Important APIs and data structures

- `xhci_find_next_ext_cap()` scans the xHCI extended capability linked list and returns the byte offset of the next matching capability.
- `struct xhci_protocol_caps` models the first fields of a Supported Protocol Capability.
- Macros decode capability IDs, next pointers, HCC extended capability pointer, port revision, port offset/count, and PSI fields.
- Constants define standard extended capability IDs such as legacy, protocol, power management, virtualization, route string, debug, and Intel vendor-specific IDs.
- Legacy ownership bits (`XHCI_HC_BIOS_OWNED`, `XHCI_HC_OS_OWNED`) and command/status bits (`XHCI_CMD_RUN`, `XHCI_IRQS`, `XHCI_STS_CNR`) support early controller handoff and halt/reset logic.

## Control flow

`xhci_find_next_ext_cap()` optionally starts from HCCPARAMS to locate the first capability pointer, then follows each capability's `NEXT` field in dword units. It returns the first capability after `start` that matches `id`, or any next capability when `id == 0`. It stops on `NEXT == 0`, invalid all-ones reads, or a missing initial pointer.

## Dependencies

The header includes `<linux/io.h>` for `readl()`. It is used by multiple xHCI implementation files through `xhci.h`, especially port array setup, debugfs extended register exposure, DbC discovery, USB4 tunnel detection, and Intel role-switch auxiliary device creation.

## Integration points

Supported protocol parsing in `xhci-mem.c` uses `XHCI_EXT_PORT_*` macros to create USB2/USB3 roothub port arrays and cache PSI data. `xhci-debugfs.c` uses the scanner to expose extended capability register sets. `xhci-dbgcap.c` locates the debug capability. `xhci-hub.c` probes the Intel SPR shadow capability for tunnel detection. `xhci-ext-caps.c` walks all capabilities looking for Intel vendor capability IDs.

## Risks

Capability traversal depends on correct MMIO base and valid `NEXT` offsets. A malformed hardware list can make discovery miss capabilities; the inline helper bounds only through list termination and all-ones checks, not `XHCI_MAX_EXT_CAPS`. Field macros assume xHCI bit layouts and must be kept consistent with the spec. Vendor-specific constants should not be used on unsupported vendors.

## Test/build signals

Build signal is broad because many xHCI files include these macros. Runtime signals include successful roothub port discovery from protocol capabilities, debug capability discovery when present, debugfs extended regset creation, and correct no-capability behavior when HCCPARAMS reports no extended capability pointer.
