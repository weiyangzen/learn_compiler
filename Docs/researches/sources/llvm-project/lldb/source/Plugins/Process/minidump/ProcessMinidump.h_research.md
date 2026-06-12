# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/ProcessMinidump.h

## Purpose
Declares the minidump postmortem process plugin and its parser/module/thread/memory-region state.

## Important APIs/data structures
- `ProcessMinidump : PostMortemProcess` implements plugin creation, core loading, memory reads, architecture, process info, memory regions, thread updates, and plugin commands.
- Public parser state `m_minidump_parser` is optional and is used by plugin command code.
- Private state includes `m_core_data`, `m_thread_list`, `m_exceptions_by_tid`, `m_command_sp`, `m_is_wow64`, and optional `m_memory_regions`.
- `WillResume` returns an error because postmortem minidumps cannot resume.

## Control flow
The process is constructed with full minidump bytes. `DoLoadCore` initializes `m_minidump_parser`, fills thread/exception/module state, and then later thread-list and memory-region APIs use that cached state lazily.

## Dependencies
Depends on `MinidumpParser`, `MinidumpTypes`, LLDB `PostMortemProcess`, `StopInfo`, `Target`, `Status`, LLVM formatting/raw streams, and optional values.

## Integration points
Used by LLDB plugin manager as the `minidump` plugin. `ThreadMinidump` instances are created from `m_thread_list`; command objects inspect `m_minidump_parser`; process APIs expose minidump memory and metadata to normal LLDB commands.

## Risks
Public parser access is convenient for command code but relies on `DoLoadCore` having succeeded. `m_is_wow64` affects architecture and context selection after module scanning, so ordering matters. Cached memory regions must be invalidated if module load state changes, but this process is effectively immutable after load.

## Test/build signals
Header changes are validated by the minidump plugin build. Runtime coverage includes load-core, memory reads, thread creation, plugin command creation, and resume rejection.
