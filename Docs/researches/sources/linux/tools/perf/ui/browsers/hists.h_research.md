# Research: sources/linux/tools/perf/ui/browsers/hists.h

## Purpose
Declares the TUI histogram browser state and the small public API used by perf browser callers.

## Important APIs/Data Structures
Defines `struct hist_browser`, which embeds `struct ui_browser` and adds histogram, selection, timer, stack, environment, block-event, filter, display, and title-callback state. Public functions are `hist_browser__new`, `hist_browser__delete`, `hist_browser__run`, and `hist_browser__init`.

## Control Flow
Callers allocate or initialize a browser, set optional fields such as `hbt`, `env`, `block_evsel`, `min_pcnt`, or `title`, run it with help text, then delete it. The embedded `ui_browser` drives rendering while the wrapper tracks perf-specific rows and selections.

## Dependencies
Includes `ui/browser.h` and forward-declares `struct evsel`; other types are supplied by including translation units from perf util headers.

## Integration Points
Used by TUI hist browsing, block histogram browsing, sample context browsing, annotation actions, and event menus.

## Risks
Because many member types are only forward-visible here, misuse can compile in callers that do not fully understand ownership. Selection fields are borrowed pointers into hists/callchain data and must not outlive the data they reference.

## Test/Build Signals
Build signal is successful compilation of TUI browser sources. Runtime signal is stable selection and title behavior when `hist_browser__run` is invoked from report/top/block paths.
