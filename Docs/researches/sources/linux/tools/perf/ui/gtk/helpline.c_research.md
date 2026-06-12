# Research: sources/linux/tools/perf/ui/gtk/helpline.c

## Purpose
Implements the generic perf helpline operations for the GTK backend using a GTK status bar.

## Important APIs/Data Structures
Exports `perf_gtk__init_helpline`, which installs a `struct ui_helpline` implementation. Uses `ui_helpline__current`, `pgctx->statbar`, and `pgctx->statbar_ctx_id`.

## Control Flow
Push/pop operations update the active GTK status bar. The formatted show path buffers output until a newline and displays only the first line by calling the generic helpline replacement path.

## Dependencies
Depends on `gtk.h`, generic `ui.h`/`helpline.h`, and GTK status-bar APIs.

## Integration Points
Registered during `perf_gtk__init`; generic `ui_helpline__*` calls then target GTK widgets instead of stderr or SLang.

## Risks
Messages are dropped when no active context exists. Static backlog state can be confused by long messages or missing newlines. Only first-line warnings fit the status-bar model.

## Test/Build Signals
Build requires GTK and generic helpline symbols. Runtime signals are visible status-bar help text and warnings during GTK report/annotate sessions.
