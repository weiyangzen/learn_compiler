# Research: sources/linux/tools/perf/ui/browsers/annotate.c

## Purpose
Implements the interactive TUI disassembly/source annotation browser for perf hist entries.

## Important APIs/Data Structures
Defines `struct annotate_browser`, rendering callbacks, hot-line rb-tree ordering, source/assembly toggling, jump/call navigation, search helpers, percent mode switching, debuginfo/type support, and public `hist_entry__tui_annotate`/`__hist_entry__tui_annotate`.

## Control Flow
Entry points ensure a symbol is annotated, initialize a `ui_browser` over `notes->src->source`, optionally switch to asm-only mode, and run the browser loop. Refresh draws annotation lines and optional jump arrows. The loop handles timers, hot-instruction cycling, source toggles, search, jump/call following, output toggles, percent base/type changes, branch counter help, type display, and exit keys. Percent recalculation rebuilds an rb-tree of hot lines.

## Dependencies
Depends on generic browser UI, helpline/UI/key modules, annotate/disassembly utilities, hist/evsel/evlist data, map/symbol/dso/thread state, debuginfo, hashmap, Slang tty setup, and global `annotate_opts`/`symbol_conf`.

## Integration Points
Integrated with perf report/top annotate actions and can recursively annotate called target symbols while preserving the original title on return.

## Risks
The code shares mutable global options across browser sessions, so toggles affect later views. Perf top lifetime is handled by copying selected hist entry state, but stale symbols or refreshed histograms still require care. Source toggling purges and regenerates annotations, so failure paths must preserve navigation. Jump drawing guards some external-target inconsistencies but still relies on annotation offsets being valid.

## Test/Build Signals
Build signal is successful TUI annotate build with disassembler and debuginfo support. Runtime signals are stable hot-line navigation, source toggling, search, jump following, timer refresh in perf top, and clean cleanup of debuginfo/type hash resources.
