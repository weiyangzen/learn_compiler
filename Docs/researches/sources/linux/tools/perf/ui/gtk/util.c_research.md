# Research: sources/linux/tools/perf/ui/gtk/util.c

## Purpose
Provides GTK context management and GTK-specific error/warning handlers for perf.

## Important APIs/Data Structures
Defines global `struct perf_gtk_context *pgctx`, exports `perf_gtk__activate_context`, `perf_gtk__deactivate_context`, and defines `perf_gtk_eops`. The context stores main-window and status/info widgets used by other GTK modules.

## Control Flow
Activation allocates a context and records the main window. Deactivation frees it through `zfree`. Error handling uses a modal GTK message dialog when possible, otherwise stderr. Warning handling uses an info bar when compiled in, or the status bar fallback.

## Dependencies
Depends on GTK, generic `perf_error_ops`, `vasprintf`, and optional `HAVE_GTK_INFO_BAR_SUPPORT`.

## Integration Points
Registered by GTK setup so generic `ui__error` and `ui__warning` route to GTK. Context functions are used by hists and annotate views.

## Risks
Activation allocates `sizeof(*pgctx)` rather than `sizeof(*ctx)`, which is equivalent only because types match. Context only initializes `main_window`; other fields must be set before use. Error paths consume `va_list` and then may reuse it for stderr fallback, which is sensitive to `va_list` lifetime rules.

## Test/Build Signals
Build requires GTK and generic util headers. Runtime signals are GTK dialogs for errors, info/status warnings, and clean context allocation/free around report windows.
