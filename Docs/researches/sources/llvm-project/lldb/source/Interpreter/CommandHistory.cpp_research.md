# Research: sources/llvm-project/lldb/source/Interpreter/CommandHistory.cpp

## Purpose
Implements LLDB command history storage, lookup, duplicate suppression, clearing, and formatted dumping.

## Important APIs/Data Structures
`CommandHistory` stores `m_history` protected by `m_mutex`. Key methods are `GetSize`, `IsEmpty`, `FindString`, `GetStringAtIndex`, `operator[]`, `GetRecentmostString`, `AppendString`, `Clear`, and `Dump`.

## Control Flow
All operations lock the recursive mutex. `FindString` recognizes history references beginning with `g_repeat_char`: doubled repeat char returns the most recent entry, numeric input returns an absolute index, and `-N` returns an entry relative to the end. `AppendString` optionally rejects an entry equal to the latest command. `Dump` clamps the stop index and prints numbered non-empty entries.

## Dependencies
Depends on `CommandHistory.h`, LLDB `Stream`, LLVM `StringRef`, and standard optional/inttypes support.

## Integration Points
Used by LLDB's command interpreter for repeat-command expansion and history display commands.

## Risks
Relative lookup computes `m_history.size() - idx`; `idx == 0` therefore produces one-past-end unless rejected by caller behavior, so tests should clarify intended semantics. Returning `StringRef` into `m_history` is safe only while entries remain stable and the caller does not mutate history. Dump skips empty commands, which affects numbering visibility.

## Test/Build Signals
Tests should cover empty history, repeat most recent, absolute lookup, relative lookup, duplicate rejection, clearing, out-of-range inputs, and dump formatting. Build signals are contained to the interpreter library.
