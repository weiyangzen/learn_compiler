# Research: sources/llvm-project/lldb/utils/lui/sourcewin.py

## Purpose
Implements the LUI source-code window. It tracks the current source file and program-counter line, caches source text, renders visible lines with PC and breakpoint markers, and responds to LLDB process and breakpoint events.

## Important APIs/Data Structures
`SourceWin` subclasses `cui.TitledWin`. Important methods include `handleEvent`, `notifyExited`, `pageUp`, `pageDown`, `refreshSource`, `getContent`, `formatContent`, `highlight`, `addBPLocations`, `removeBPLocations`, and `handleBPEvent`.

## Control Flow
Keyboard events scroll the view. LLDB process stop events select the current frame line entry, load the corresponding file, update the view origin around the PC line, and redraw. Breakpoint events are parsed into path-to-line sets, merged or removed from `self.breakpoints`, and then trigger a redraw.

## Dependencies
Depends on `cui`, `curses`, `lldb`, `lldbutil`, `re`, and `os`. Optional Pygments support is attempted but then disabled by explicit assignment.

## Integration Points
Constructed by `LLDBUI` with a debugger driver source manager. It consumes `lldb.SBEvent` process and breakpoint events from the common UI queue and uses `lldbutil.get_description` to parse breakpoint location descriptions.

## Risks
The breakpoint parser depends on human-readable LLDB descriptions. `removeBPLocations` raises a string, which is invalid in Python 3. `updateViewline` uses `/`, producing floats in Python 3 and causing slicing/addstr issues unless coerced. Syntax highlighting is intentionally disabled.

## Test/Build Signals
Validated by stopping at source locations, adding/removing breakpoints, and scrolling in LUI. There are no direct tests in the assigned files.
