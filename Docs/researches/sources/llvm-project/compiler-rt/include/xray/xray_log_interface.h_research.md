# Research: sources/llvm-project/compiler-rt/include/xray/xray_log_interface.h

## Purpose

`xray_log_interface.h` declares the plugin-style logging interface that lets XRay runtime modes register, select, initialize, finalize, flush, and expose in-memory log buffers.

## Important APIs/Data Structures

Important enums are `XRayLogInitStatus`, `XRayLogFlushStatus`, and `XRayLogRegisterStatus`. `XRayLogImpl` holds `log_init`, `log_finalize`, `handle_arg0`, and `flush_log` function pointers. Public APIs include `__xray_set_log_impl()`, mode registration/selection/get-current functions, init/finalize/flush functions, binary and string mode initialization, buffer iterator registration, and `__xray_log_process_buffers()`. `XRayBuffer` describes raw buffer spans.

## Control Flow

A logging mode registers an `XRayLogImpl` under a mode string, callers select a mode, initialize it with structured or string configuration, patch XRay sleds through the core interface, finalize logging, then flush or process buffers. Buffer processing repeatedly invokes an iterator until it returns an empty buffer.

## Dependencies

The header includes `xray/xray_interface.h` for patching and entry type declarations and `<stddef.h>` for sizes.

## Integration Points

FDR and other XRay logging modes install themselves through this ABI. The interface is the bridge between generic XRay sled dispatch and mode-specific storage, flushing, and buffer-export behavior.

## Risks

`XRayLogImpl` is ABI-sensitive; all function pointers must be non-null for a valid implementation. The deprecated direct installation/init APIs can replace implementations without finalizing old state. Buffer processors must not mutate raw buffers and must understand or preserve their mode-specific layout.

## Test/Build Signals

Build signals include successful compilation of logging modes against this header. Runtime signals include duplicate mode rejection, missing mode errors, init/finalize state transitions, flush status reporting, current mode visibility, and correct end-of-buffer iteration through an empty `XRayBuffer`.
