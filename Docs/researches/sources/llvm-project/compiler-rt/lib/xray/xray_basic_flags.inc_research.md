# Research: sources/llvm-project/compiler-rt/lib/xray/xray_basic_flags.inc

## Purpose

`xray_basic_flags.inc` is the X-macro list of XRay basic logging mode options.

## Important APIs and Data Structures

It requires `XRAY_FLAG(Type, Name, DefaultValue, Description)` and defines `func_duration_threshold_us`, `max_stack_depth`, and `thread_buffer_size`.

## Control Flow

The file is included under different macro definitions to declare fields, assign defaults, and register parser entries.

## Dependencies

It depends on includers defining `XRAY_FLAG` and sanitizer flag parser type support.

## Integration Points

Basic logging uses these options to filter short calls, bound per-thread shadow stack size, and size per-thread event buffers.

## Risks

Defaults trade trace volume against memory and fidelity. Renaming options breaks user configuration compatibility.

## Test and Build Signals

Runtime signals include basic mode honoring threshold, stack-depth, and thread-buffer-size settings from default hooks or `XRAY_OPTIONS`.
