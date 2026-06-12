# Research: sources/linux/tools/perf/ui/browsers/hists.c

## Purpose
Implements the SLang/TUI histogram browser used by perf report/top and block views. It renders `struct hists` trees, callchains, hierarchy views, event-selection menus, context menus, script hooks, annotation actions, zoom filters, and dump-to-file behavior.

## Important APIs/Data Structures
Core APIs include `hist_browser__new`, `hist_browser__init`, `hist_browser__run`, `hist_browser__delete`, `evlist__tui_browse_hists`, and `block_hists_tui_browse`. The central data structure is `struct hist_browser`, wrapping `struct ui_browser` with current `hists`, selected `hist_entry`, selected `map_symbol`, timer, filter state, hierarchy counts, and block-event context. Local structures such as `popup_action`, `evsel_menu`, `hpp_arg`, and `callchain_print_arg` carry interaction, menu, and rendering state.

## Control Flow
Initialization installs TUI-specific HPP color callbacks and sample-browse config. Browser refresh paths compute visible rows, filtered entries, hierarchy entries, and callchain rows. `hist_browser__run` shows a browser and loops on keys/timer events; hotkeys expand/collapse callchains, toggle headers, update timers, and return unhandled keys to higher-level loops. `evsel__hists_browse` handles per-event histogram navigation and context menus; `evlist__tui_browse_hists` chooses between direct browsing and the event menu.

## Dependencies
Depends on perf util hist, evsel/evlist, callchain, maps, symbols, branch/block info, pstack, top/report timers, SLang UI browser helpers, helpline, annotate browser support, scripts, res-sample, srcline, units, and time formatting.

## Integration Points
This is the main TUI consumer of `ui/hist.c` HPP formats, `ui/browser` primitives, script browsing, map browsing, symbol annotation, data-file switching, and evlist selection. Return keys such as `K_SWITCH_INPUT_DATA`, `K_RELOAD`, `K_TAB`, and `K_UNTAB` are part of the command-level navigation contract.

## Risks
Row accounting is delicate because filters, hierarchy nodes, headers, horizontal scrolling, and unfolded callchains all affect indexes. Context-menu actions mutate global `symbol_conf`, hists filters, and elided columns, so stale selection or missed reset calls can corrupt navigation. Command construction for scripts uses shell strings and selected symbol/thread names, which is an injection-sensitive surface. Many paths assume selected entries/maps/symbols remain valid after timers or reloads.

## Test/Build Signals
Build requires SLang/TUI support and the surrounding perf util types. Runtime signals include correct report/top browsing, expansion/collapse, annotation launch, script launch, DSO/thread/socket zoom, lost-event warnings, hierarchy display, and `perf.hist.N` dumps. Good smoke tests are `perf report --tui`, grouped-event reports, hierarchy reports, callchain modes, and block histogram browsing.
