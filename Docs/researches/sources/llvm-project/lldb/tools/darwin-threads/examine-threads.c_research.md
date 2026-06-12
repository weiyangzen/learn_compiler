# Research: sources/llvm-project/lldb/tools/darwin-threads/examine-threads.c

## Purpose

`examine-threads.c` implements a Darwin command-line tool, described in usage as `tdump`, that attaches to a process by pid or name and prints process/thread state, Mach thread identifiers, PCs, suspend counts, queue information, and optional verbose scheduling data.

## Important APIs and Data Structures

- Process helpers include `get_pid_for_process_name`, `get_process_name_for_pid`, and `get_kinfo_proc_for_pid`.
- Thread helpers include `get_thread_basic_info`, `get_thread_identifier_info`, `get_current_pc`, `get_proc_threadinfo`, and `inferior_namespace_mach_port_num`.
- Darwin APIs include `proc_listpids`, `proc_pidpath`, `sysctl`, `task_for_pid`, `task_info`, `task_threads`, `thread_info`, `thread_get_state`, `mach_port_names`, and `csops`.
- Command options are `-l` loop, `-v` verbose, and `-r` resume when done.

## Control Flow

`main` parses a pid or process name and optional flags. For names, it scans all processes and chooses the highest pid if multiple names match. It prints process state from `kinfo_proc`, reports whether the process is traced or restricted by code signing, obtains the task port with `task_for_pid`, and prints the task suspend count.

The main loop calls `task_threads`, then for each thread retrieves basic info, identifier info, current PC, optional proc thread info, dispatch queue address, and verbose port/timing/scheduling details. In loop mode it repeats after a short sleep. At exit, `-r` calls `task_resume` the requested number of times, then deallocates Mach resources and frees allocated strings.

## Dependencies

This file depends on Darwin private/public process and Mach APIs, architecture-specific thread state structures for x86, arm, and arm64, sufficient permissions for `task_for_pid`, and the private `csops` declaration for code-signing status.

## Integration Points

The tool is a diagnostic companion for LLDB/debugserver development. It can inspect target process thread states, Mach port namespace mappings, dispatch queue addresses, and suspend counts that are directly relevant to debugger attach, stop, and resume behavior.

## Risks

The tool exits on many recoverable errors, so one inaccessible process or thread query failure ends the run. It requires elevated or entitled `task_for_pid` access. Some verbose flag parsing ignores the five-argument case despite allowing `argc == 5`, and architecture branches in `get_current_pc` rely on compile-time host architecture. The use of private declarations and code-signing flags is Darwin-version sensitive.

## Test and Build Signals

Signals include successful build on Darwin with Mach/libproc headers, useful output for a known pid, name lookup behavior with multiple matches, verbose reporting of Mach ports and CPU timing, loop mode refreshes, and correct resume behavior when inspecting a suspended task with `-r`.
