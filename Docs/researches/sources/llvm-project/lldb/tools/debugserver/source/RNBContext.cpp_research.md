# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBContext.cpp

## Purpose

This file implements `RNBContext`, the remote nub context object that tracks the active process, launch arguments and environment, working directory, process event state, launch status, detach behavior, and ignored Mach exceptions. It also owns the process-status watcher thread that converts low-level DNB process events into `PThreadEvent` bits for the remote protocol layer.

## Important APIs and Data Structures

- `EnvironmentAtIndex` and `ArgumentAtIndex` return stored launch environment and argument entries by index.
- `PushEnvironmentIfNeeded` appends an environment entry only when no existing entry has the same key before `=`.
- `SetWorkingDirectory` validates a path with `stat` before storing it.
- `SetProcessID` stops any existing status thread, updates `m_pid`, and starts a new status thread for valid processes.
- `StartProcessStatusThread` creates `m_pid_pthread` and waits for `event_proc_thread_running`.
- `StopProcessStatusThread` waits up to two seconds for `event_proc_thread_exiting`.
- `ThreadFunctionProcessStatus` waits on `DNBProcessWaitForEvents`, maps process, stdio, and profile events into context event bits, waits for reset acknowledgements when requested, resets DNB events, and exits on invalid/exited/detached states.
- `EventsAsString`, `LaunchStatusAsString`, `ProcessStateRunning`, `AddIgnoredException`, and `AddDefaultIgnoredExceptions` provide utility views and exception filtering.

## Control Flow

Destroying a context invalidates the process ID, which stops the watcher thread when one is running. Setting a valid process ID starts the watcher thread; the starter waits until the thread marks itself running. The watcher obtains the global `RNBRemote` shared pointer, uses its context, then loops waiting for process running/stopped, stdio, and profile events. For each event, it sets the corresponding `PThreadEvent` bit and optionally waits for the consumer to reset it. Process terminal states end the loop, after which the thread clears the running bit and sets the exiting bit.

## Dependencies

The file depends on `RNBContext.h`, `CFString.h`, `DNB.h`, `DNBLog.h`, `RNBRemote.h`, and `MacOSX/MachException.h`, plus `<sstream>`, `<sys/stat.h>`, and Apple pthread/scheduler headers under `__APPLE__`. It uses `DNBTimer::OffsetTimeOfDay`, DNB process event APIs, DNB process state APIs, and Mach exception mask conversion.

## Integration Points

`RNBContext` is tied to the global `g_remoteSP`; the status thread resolves the active remote and then operates on `remote->Context()`. Its event bits are consumed by the remote protocol loop to react to process state changes, incoming stdio, profile data, and packet-reader events. Launch code uses the stored argument, environment, stdio path, working directory, launch flavor, and launch status fields declared in the header.

## Risks

- `StopProcessStatusThread` waits for thread exit but does not signal cancellation or join the pthread; if the DNB wait does not complete, the thread may outlive the expected stop window.
- `ThreadFunctionProcessStatus` ignores its `arg` context after resolving `g_remoteSP`, so global remote lifetime and identity must match the created thread.
- `EventsAsString` checks `event_read_thread_running` twice and never emits `event_read_thread_exiting`.
- `SetWorkingDirectory` calls `stat(path, ...)` without a null check.
- `PushEnvironmentIfNeeded` treats strings without `=` as whole keys and silently keeps the first matching key.
- Default ignored exceptions are hard-coded to bad access, bad instruction, and arithmetic masks.

## Test and Build Signals

Build coverage requires the DNB and Mach exception APIs plus pthread support. Runtime tests should cover process ID transitions, watcher thread startup/shutdown, mapping each DNB event to the correct context bit, reset-ack waits, environment de-duplication, working-directory validation, launch-status string formatting, and ignored exception name handling. Logging under `LOG_RNB_PROC` is the main built-in diagnostic signal.
