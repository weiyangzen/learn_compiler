# Research: sources/llvm-project/lldb/source/Host/common/Editline.cpp

## Purpose
`Editline.cpp` implements LLDB's libedit-backed line editor, including single-line input, multi-line input, command history, completion display, autosuggestions, prompt rendering, terminal resize handling, and interrupt/cancel behavior. It bridges LLDB's `ConnectionFileDescriptor` input model and `LockableStreamFile` output model to libedit callbacks.

## Important APIs and Data Structures
The central type is `lldb_private::line_editor::Editline`. Important public APIs are `GetLine`, `GetLines`, `SetPrompt`, `SetContinuationPrompt`, `Interrupt`, `Cancel`, `Refresh`, `PrintAsync`, and callback setters exposed through the header. `EditlineHistory` wraps libedit `HistoryW`, lazily computes the history file path under `HostInfo::GetUserLLDBDir()`, and shares history instances by editor prefix through a static weak map. Multi-line editing state lives in `m_input_lines`, `m_current_line_index`, `m_current_prompt`, `m_revert_cursor_index`, and terminal geometry fields.

## Control Flow
Construction stores streams, input `FILE *`, and creates a shared history. `ConfigureEditor` initializes or reinitializes libedit, registers prompt/get-character callbacks, sources user `.editrc`, and binds LLDB-specific commands. `GetLine` configures single-line mode and calls `el_wgets`; `GetLines` configures multi-line mode, repaints the input block, then loops through pushed libedit commands until the editor status is no longer editing. Character input enters through `GetCharacter`, which repaints prompts, tracks terminal row changes, releases output locks around blocking reads, handles interruption, and converts UTF-8 to editline characters when needed. Editing commands update `m_input_lines`, repaint with ANSI cursor movement, and return libedit command codes.

## Dependencies
This file depends on libedit APIs, LLDB host abstractions (`HostInfo`, `StreamFile`, `ConnectionFileDescriptor` through the header), utility classes (`CompletionRequest`, `StringList`, `Status`, `SelectHelper`, `AnsiTerminal`), and LLVM support for UTF conversion, locale, filesystem, and threading. It also uses POSIX `FILE *`, `fileno`, and ANSI terminal escape sequences.

## Integration Points
The debugger command interpreter uses this as the interactive input frontend. Completion and autosuggestion callbacks integrate parser-specific logic without embedding parser rules here. History integrates with `~/.lldb/<prefix>-history` or `-widehistory`. `PrintAsync` lets asynchronous debugger output temporarily clear and later restore the active edit buffer.

## Risks
Cursor accounting is fragile because libedit edits one logical line while LLDB paints a multi-line block manually. Terminal width changes, prompt ANSI sequences, wide-character builds, and line wrapping can desynchronize display state. `IsInputPending` uses `select` on a `FILE *` descriptor and is explicitly noted as unsuitable for Windows-style non-socket handles. Locks must be released before blocking reads or completion paging input, otherwise interrupts can deadlock.

## Test/Build Signals
Build coverage depends on libedit configuration and `LLDB_EDITLINE_USE_WCHAR`. Useful tests are interactive command input, multi-line expression entry, history recall, completion paging, autosuggestion acceptance, terminal resize, interrupt/cancel while blocked in input, and UTF-8 input in wide-character builds.
