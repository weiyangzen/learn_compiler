# Research: sources/linux/drivers/usb/host/xhci-dbg.c

## Purpose
`xhci-dbg.c` provides small xHCI debugging helpers. In this source snapshot it converts slot context state into a printable slot-state string and exports a trace helper that emits the same formatted message through both xHCI debug logging and a trace callback.

## Important APIs and Data Structures
- `xhci_get_slot_state()` accepts an `xhci_hcd` and container context, obtains the slot context, extracts `dev_state`, and returns the string from `xhci_slot_state_string()`.
- `xhci_dbg_trace()` accepts an xHCI instance, a trace callback taking `struct va_format *`, and a printf-style format string; it logs via `xhci_dbg()` and then calls the trace hook.
- `EXPORT_SYMBOL_GPL(xhci_dbg_trace)` makes the trace helper available to other GPL xHCI components/modules.

## Control Flow
`xhci_get_slot_state()` is a straight-line helper: get slot context, decode `GET_SLOT_STATE(le32_to_cpu(slot_ctx->dev_state))`, and stringify. `xhci_dbg_trace()` starts a varargs list, wraps it in `struct va_format`, prints it with `xhci_dbg(xhci, "%pV\n", &vaf)`, invokes the supplied trace callback with the same formatted object, and ends the varargs list.

## Dependencies
The file depends on `xhci.h` for xHCI structures, `xhci_get_slot_ctx()`, `GET_SLOT_STATE`, `xhci_slot_state_string()`, `xhci_dbg()`, and required kernel varargs/format types. The trace callback is supplied by the caller, typically from xHCI tracepoint integration.

## Integration Points
The helper is part of the xHCI driver's debug surface and can be used by other xHCI files needing consistent debug-plus-trace emission. Slot state decoding integrates with context-management code that owns `struct xhci_container_ctx`.

## Risks
`xhci_dbg_trace()` passes a `va_format` backed by a live `va_list`; the trace callback must consume it synchronously and not retain the pointer. `xhci_get_slot_state()` assumes the container context contains a valid slot context. The file is small, so most behavior depends on definitions in `xhci.h` and surrounding xHCI code.

## Test and Build Signals
Build signals include successful linkage against `xhci.h` helpers and GPL symbol export. Runtime validation is visible through debug logs and trace output showing matching formatted messages, plus correct string values for slot context states during xHCI device lifecycle debugging.
