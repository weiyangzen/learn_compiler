# Research: sources/linux/tools/tracing/rtla/src/actions.h

## Purpose
This header defines RTLA's action model for threshold and end-of-run hooks. It exposes the enum, storage structures, iteration macro, and public action-management functions used by the common tool runner and mode parsers.

## Important APIs/Data Structures
`enum action_type` defines `ACTION_NONE`, `ACTION_TRACE_OUTPUT`, `ACTION_SIGNAL`, `ACTION_SHELL`, `ACTION_CONTINUE`, and `ACTION_FIELD_N`. `struct action` stores one action with a tagged union for trace output path, signal number/pid, or shell command. `struct actions` stores a growable array, presence flags, `continue_flag`, and an external `tracefs_instance *trace_output_inst`.

## Control Flow
The header has no direct control flow, but `for_each_action(actions, action)` controls iteration over `list[0..len)`. Callers initialize with `actions_init()`, add or parse actions, perform them, and finally destroy them.

## Dependencies
It includes `<tracefs.h>` for trace output instances and `<stdbool.h>` for flags. Consumers must link against `actions.c` and libtracefs-capable trace helpers.

## Integration Points
`common.h` embeds `struct actions threshold_actions` and `end_actions` inside `struct common_params`. `common.c` checks `present[ACTION_TRACE_OUTPUT]` to allocate trace-output instances and checks `continue_flag` through `should_continue_tracing()`.

## Risks
The `present` array size depends on `ACTION_FIELD_N`; enum changes must keep indexes valid. `trace_output_inst` is externally owned, so performing trace output before it is initialized will fail. `continue_flag` is sticky after `actions_perform()` and can affect later threshold handling.

## Test/Build Signals
Compilation confirms action enum and structure users agree. Runtime tests should exercise all action types, dynamic growth beyond `action_default_size`, and teardown via `actions_destroy()`.
