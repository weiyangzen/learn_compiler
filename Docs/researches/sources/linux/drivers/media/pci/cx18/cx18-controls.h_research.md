# Research: sources/linux/drivers/media/pci/cx18/cx18-controls.h

## Purpose
This small header exposes the cx18-specific `cx2341x_handler_ops` table used by the driver core during encoder control-handler initialization.

## Important APIs/Data Structures
The single public symbol is `extern const struct cx2341x_handler_ops cx18_cxhdl_ops;`. It represents callbacks for MPEG/audio/video control changes implemented in `cx18-controls.c`.

## Control Flow
There is no executable flow in the header. During probe initialization, `cx18-driver.c` assigns `cx->cxhdl.ops = &cx18_cxhdl_ops` before calling `cx2341x_handler_init()`.

## Dependencies
The declaration depends on the including translation unit already knowing `struct cx2341x_handler_ops`, normally through `cx18-driver.h` and media encoder headers.

## Integration Points
This file connects the driver core to the controls implementation without requiring `cx18-driver.c` to know the callback details. It is also included by fileops/ioctl code that shares control-related state.

## Risks
Because this is only a declaration, the main risk is type visibility or stale declaration if the cx2341x API changes. A mismatch would fail at compile time.

## Test/Build Signals
Successful build/link confirms the ops table is defined once and has the expected type. Runtime control tests exercise the implementation through the handler, not through this header directly.
