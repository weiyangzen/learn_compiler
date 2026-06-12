# Research: sources/llvm-project/lldb/source/Core/IOHandlerCursesGUI.cpp

## Purpose

`IOHandlerCursesGUI.cpp` implements LLDB's terminal GUI IO handler when `LLDB_ENABLE_CURSES` is enabled. It builds a curses/panel based interface around the debugger with a menu bar, source/disassembly view, variables view, threads/backtrace tree, optional registers and breakpoints views, status bar, modal forms, help dialogs, and search/completion popups. The public entry point is `IOHandlerCursesGUI`, which adapts LLDB's `IOHandler` lifecycle to the internal `Application` event loop.

The file is intentionally self-contained: most UI primitives, field widgets, form logic, menu logic, tree views, value-object views, and concrete debugger actions live in this translation unit behind the curses feature gate.

## Important APIs and Data Structures

The exported class methods are `IOHandlerCursesGUI::Activate`, `Deactivate`, `Run`, `Cancel`, `Interrupt`, `GotEOF`, and `TerminalSizeChanged`. `Activate` lazily constructs the `Application`, creates the main window layout, installs menu and window delegates, initializes color pairs, and defines custom key sequences for Shift-Tab and Alt-Enter. `Run` delegates to `Application::Run` and marks the handler done afterward.

The internal `lldb_private::curses` namespace provides the UI foundation:

- `Point`, `Size`, and `Rect` model terminal geometry and support inset, status/menu bar extraction, and horizontal or vertical splits.
- `Surface` wraps a curses `WINDOW *` and centralizes drawing operations, color handling, subwindow/subpad creation, truncating text output, and ANSI color escape conversion through `OutputColoredStringTruncated`.
- `Pad` owns a curses pad for scrollable off-screen drawing.
- `Window` owns or references a curses window plus a curses `PANEL`, manages subwindows, active focus, bounds changes, help popups, drawing delegation, and key dispatch.
- `WindowDelegate`, `MenuDelegate`, `FieldDelegate`, `FormDelegate`, `SearcherDelegate`, and `TreeDelegate` are the main callback interfaces used to separate rendering/input behavior from window ownership.

The form subsystem includes `TextFieldDelegate`, `IntegerFieldDelegate`, file/directory/architecture field delegates, `BooleanFieldDelegate`, `ChoicesFieldDelegate`, list and mapping delegates, environment-variable delegates, `FormAction`, `FormDelegate`, and `FormWindowDelegate`. Concrete forms include `TargetCreateFormDelegate`, `ProcessAttachFormDelegate`, `ProcessLaunchFormDelegate`, and `DetachOrKillProcessFormDelegate`.

The debugger data views are built from `TreeItem`, `TreeWindowDelegate`, `FrameTreeDelegate`, `ThreadTreeDelegate`, `ThreadsTreeDelegate`, `BreakpointLocationTreeDelegate`, `BreakpointTreeDelegate`, `BreakpointsTreeDelegate`, `Row`, `ValueObjectListDelegate`, `FrameVariablesWindowDelegate`, `RegistersWindowDelegate`, `StatusBarWindowDelegate`, and `SourceFileWindowDelegate`.

## Control Flow

Compilation first passes through `#if LLDB_ENABLE_CURSES`; if curses is disabled, this file contributes no implementation body for the GUI. When active, `IOHandlerCursesGUI::Activate` creates the curses `Application` with the handler streams, builds top-level menu models, initializes curses via `Application::Initialize`, creates the main subwindows, assigns delegates, and configures color/key mappings.

`Application::Run` is the central event loop. It draws the root window when `m_update_screen` is set, updates curses panels, hides the cursor at the top-left, and calls `doupdate`. Input is read via `Window::GetChar` under `halfdelay`, so the loop can also poll forwarded debugger events. On timeout, the loop drains forwarded events and redraws for process broadcaster events. On key input, it calls `Window::HandleChar`; handled keys trigger redraws, Ctrl-L forces a full redraw, and `eQuitApplication` exits. On Apple platforms, the loop special-cases Terminal.app F1-F4 escape sequences.

`Window::HandleChar` first routes input to the active child window, then to its own delegate, then to non-activatable subwindows such as the menu bar. This ordering lets modals and selected panes consume input while still allowing global menu accelerators.

Menu actions flow through `Menu::WindowDelegateHandleChar` into `ApplicationDelegate::MenuDelegateAction`. That delegate creates modal forms, toggles views, steps/continues/halts/detaches/kills processes, dynamically populates process-thread menu entries, and opens GUI help. Forms use `FormWindowDelegate` to draw a scrollable pad of visible fields and actions, validate fields through `FieldDelegateExitCallback`, and run the selected `FormAction`.

The source view redraw path inspects the current execution context. For stopped processes it updates thread/frame/source context, displays source lines when available, otherwise disassembles the current function or symbol. It highlights the selected line, PC line, breakpoints, and stop reason. Its key handler scrolls, toggles breakpoints, sets one-shot run-to-line breakpoints, resumes, detaches, steps, and changes selected frames.

Tree and value-object views recalculate visible rows during draw, cache generated children by stop ID or selected context, and respond to arrow/page/space keys for navigation and expansion. Variables and registers update from the selected frame only when the frame block or stack ID changes.

## Dependencies

The file depends directly on curses and panel APIs: `newterm`, `endwin`, `delscreen`, `start_color`, `init_pair`, `define_key`, `newwin`, `subwin`, `derwin`, `newpad`, `copywin`, `new_panel`, `update_panels`, `doupdate`, and drawing/input functions such as `wgetch`, `waddnstr`, `box`, `wattron`, and `halfdelay`.

LLDB dependencies include `Debugger`, `IOHandler`, `FormatEntity`, `SourceManager`, `CommandInterpreter`, `CommandCompletions`, `PluginManager`, `OptionGroupPlatform`, `Target`, `Process`, `Thread`, `StackFrame`, `RegisterContext`, `ValueObject`, `ValueObjectRegister`, `Breakpoint` and `BreakpointLocation`, `Module`, `Function`, `Symbol`, `CompileUnit`, `Block`, `VariableList`, `Status`, `StreamString`, `StringList`, and state helpers such as `StateIsStoppedState` and `StateIsRunningState`.

LLVM support dependencies include `llvm::StringRef`, formatted stream support used through LLDB streams, and character classification helpers such as `llvm::isPrint`.

Platform-specific behavior appears in two places: curses headers are selected based on `CURSES_HAVE_NCURSES_CURSES_H`, Windows includes `lldb/Host/windows/windows.h`, and Apple builds include `<deque>` plus a function-key escape workaround.

## Integration Points

`IOHandlerCursesGUI` integrates with LLDB's IO handler stack through the base `IOHandler` type and uses `m_input_sp`, `m_output_sp`, `m_debugger`, and `SetIsDone`. `Interrupt` delegates to `CommandInterpreter::IOHandlerInterrupt`.

The application integrates with debugger events by creating a listener named `lldb.IOHandler.curses.Application`, calling `debugger.EnableForwardEvents`, watching process broadcaster events, and cancelling forwarding after the loop exits.

The UI integrates with target/process/thread state through the debugger's selected execution context. Menu and source actions call target/process APIs directly: `CreateTarget`, `DeleteTarget`, `Attach`, `Launch`, `Resume`, `Halt`, `Destroy`, `Detach`, thread stepping, selected-thread updates, selected-frame updates, breakpoint creation/removal, core loading, symbol file assignment, and platform file assignment.

The forms integrate with LLDB launch and attach configuration objects. `ProcessLaunchFormDelegate` builds `ProcessLaunchInfo`, `Args`, `Environment`, flags, architecture, shell, file actions, working directory, plugin name, and inherited TCC flags. `ProcessAttachFormDelegate` builds `ProcessAttachInfo`. `TargetCreateFormDelegate` uses `OptionGroupPlatform`, `LoadDependentFiles`, `FileSpec`, and target/module/process setup APIs.

The rendering layer integrates with LLDB formatting and source/disassembly services. `FormatEntity` renders frame/thread/process/status text, `SourceManager::File` supplies source lines, `Function` and `Symbol` produce disassembly, and `ValueObjectUpdater` keeps value objects tied to the current process stop state.

## Risks

The code has high coupling between UI input, terminal geometry, debugger state, and process control. Small changes to key handling or focus routing can affect modal forms, menu accelerators, and pane-specific shortcuts at the same time.

Terminal behavior is inherently platform-sensitive. The file already carries custom key definitions and an Apple-specific F-key workaround; changes to escape handling, `halfdelay`, or `define_key` can regress particular terminals without compile-time evidence.

Several paths rely on live debugger objects remaining valid while drawing or handling keys. The code uses locks around thread and breakpoint lists in selected places, but many delegates cache raw pointers, identifiers, stop IDs, stack IDs, frame blocks, and symbol scopes. Any changes that alter lifetime or update cadence need careful review against process stop/resume events.

Geometry arithmetic is manual and sometimes assumes positive widths/heights. Very small terminal sizes, hidden fields, empty lists, and split rectangles can expose off-by-one or invalid-subwindow behavior.

The form and field framework performs validation as focus leaves fields or actions execute. Required-field, file-system, arch, and integer conversion paths can produce user-visible errors, but invalid content can still be present while navigating. `IntegerFieldDelegate::GetInteger` assumes parseable content after validation.

Source/disassembly breakpoint toggling scans existing breakpoints and removes whole breakpoints by ID when a matching location is found. That is simple but can be surprising for multi-location breakpoints.

One notable implementation risk visible in this file is stream selection in `Activate`: the `Application` constructor receives `m_output_sp ? m_input_sp->GetStream() : nullptr` for the output stream. If intentional, it depends on input and output sharing the same stream; otherwise it looks like a likely typo that should be tested before changing because terminal ownership is delicate.

## Test/Build Signals

The primary build signal is the `LLDB_ENABLE_CURSES` preprocessor gate. This file only builds its implementation when curses support is enabled and requires compatible curses and panel headers/libraries. Header selection also depends on `CURSES_HAVE_NCURSES_CURSES_H`.

The file contains compile-time checks for curses color-pair layout through `static_assert(LastColorPairIndex == 18, "Color indexes do not match.")`; color enum order and `init_pair` setup must remain synchronized.

The source includes no local unit-test harness or explicit test references. Most behavior is interactive and event driven, so meaningful validation likely requires a curses-enabled LLDB build plus manual or integration testing in a real terminal.

High-value manual smoke signals include launching the curses GUI, confirming the initial Menubar/Source/Variables/Threads/Status layout, using F1-F6/menu accelerators, opening help with `h`, switching panes with Tab and Shift-Tab, resizing the terminal, creating a target, launching or attaching to a process, stepping/continuing from the source pane, toggling source and disassembly breakpoints, and enabling/disabling Variables, Registers, and Breakpoints views.

Regression-prone build signals include curses-disabled builds still compiling without this implementation, ncurses header variants, Apple terminal key handling, Windows include compatibility, and any compiler diagnostics from format attributes on `Surface::Printf` and `PrintfTruncated`.
