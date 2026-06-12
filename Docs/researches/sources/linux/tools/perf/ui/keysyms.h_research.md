# Research: sources/linux/tools/perf/ui/keysyms.h

## Purpose
Defines perf UI key constants in terms of SLang key symbols and declares key-name formatting.

## Important APIs/Data Structures
Defines navigation constants (`K_DOWN`, `K_ENTER`, `K_ESC`, etc.), synthetic non-key events (`K_TIMER`, `K_ERROR`, `K_RESIZE`, `K_SWITCH_INPUT_DATA`, `K_RELOAD`), and `key_name`.

## Control Flow
Input backends return these constants to browser loops. Higher-level browser code switches on them for navigation, timers, reloads, and data switching.

## Dependencies
Includes `libslang.h`, so all users depend on SLang key definitions in TUI-enabled builds.

## Integration Points
Used throughout TUI browser, map browser, script input, and setup utilities.

## Risks
Synthetic negative key codes must not collide with backend returns. The header is SLang-specific, so non-SLang UI code should avoid depending on it unless guarded.

## Test/Build Signals
Build signal is successful TUI compilation. Runtime signal is consistent navigation across arrow keys, paging keys, tab switching, timers, reloads, and ESC/quit paths.
