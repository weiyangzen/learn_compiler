# Research: sources/linux/tools/perf/ui/browser.c

## Purpose
Implements the generic Slang-backed `ui_browser` navigation, rendering, colors, scrollbars, dialogs, and data-structure adapters.

## Important APIs/Data Structures
Important APIs include color setters, coordinate writers, `ui_browser__show/hide/refresh/run`, resize handling, warning/help/dialog wrappers, `ui_browser__list_head_*`, `ui_browser__rb_tree_*`, `ui_browser__argv_*`, graph drawing, jump arrows, fused-instruction markers, and `ui_browser__init`.

## Control Flow
A browser is shown with title and helpline, refreshed under `ui__lock`, then `ui_browser__run` reads keys and updates index/top/top_idx via callback `seek`. Refresh callbacks draw visible rows; shared code fills blank regions and draws scrollbars. Resize keys recompute dimensions and redraw title/help. Adapter functions implement seek/refresh for list heads, rbtrees, and argv arrays.

## Dependencies
Depends on Slang (`libslang.h`/`SLsmg`/`SLtt`), perf UI locking, helpline, key symbols, config/color utilities, Linux list/rbtree helpers, and zalloc/string utilities.

## Integration Points
Used by annotate, header, hists, and other perf TUI screens as the base interaction engine.

## Risks
Navigation assumes callbacks keep `top` valid and that `nr_entries` matches visible entries. Filtered list seeking asserts non-null entries. Color config parsing stores pointers into allocated strings, so lifetime is process-wide. Terminal resize paths must be called under the right UI state.

## Test/Build Signals
Build signal is successful perf TUI build with Slang. Runtime signals are stable scrolling, resize recovery, help windows, and no stale selections after entry-count updates.
