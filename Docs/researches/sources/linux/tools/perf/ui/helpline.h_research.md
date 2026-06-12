# Research: sources/linux/tools/perf/ui/helpline.h

## Purpose
Declares the generic helpline interface shared by perf UI backends.

## Important APIs/Data Structures
Defines `struct ui_helpline` with `pop`, `push`, and formatted `show` callbacks. Declares global `helpline_fns`, current/last message buffers, initialization, and push/printf/show helpers.

## Control Flow
Backends call `ui_helpline__init` or backend-specific init to assign `helpline_fns`. Callers use wrapper functions, not backend callbacks directly.

## Dependencies
Includes stdio and stdarg for formatted message plumbing.

## Integration Points
Included by generic UI code, TUI/GTK implementations, and browser modules that display contextual messages.

## Risks
The header exposes global buffers, so backends can share mutable state with weak encapsulation. `ui_helpline__last_msg` is declared here but provided by TUI code, making linkage configuration-dependent.

## Test/Build Signals
Build signal is successful linkage with exactly one backend providing required externs in supported configurations. Runtime signal is consistent helpline text replacement across backend-specific screens.
