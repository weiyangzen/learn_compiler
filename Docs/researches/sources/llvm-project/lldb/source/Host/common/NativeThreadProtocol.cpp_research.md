# Research: sources/llvm-project/lldb/source/Host/common/NativeThreadProtocol.cpp

## Purpose
`NativeThreadProtocol.cpp` implements the base constructor for LLDB native thread protocol objects. It binds a native thread abstraction to its owning native process and thread id.

## Important APIs and Data Structures
The relevant type is `NativeThreadProtocol`, which stores `m_process` and `m_tid`. The constructor takes a `NativeProcessProtocol&` and `lldb::tid_t`.

## Control Flow
Construction initializes the process reference and thread id. All behavior beyond storage is supplied by methods declared or defined elsewhere, usually by platform-specific subclasses.

## Dependencies
The file depends on `NativeThreadProtocol.h`, `NativeProcessProtocol.h`, and `NativeRegisterContext.h`.

## Integration Points
`NativeProcessProtocol` stores vectors of `NativeThreadProtocol` objects, uses them for watchpoint and breakpoint propagation, and retrieves each thread's `NativeRegisterContext`. Platform backends derive from this base for Linux, Darwin, Windows, or remote-native thread behavior.

## Risks
Because this file only stores references, lifetime correctness depends on the owning process outliving its thread objects. Subclasses must implement register, stop, and hardware debug behavior; the base constructor does not validate ids.

## Test/Build Signals
Tests should be in platform subclasses: verify thread id preservation, process reference access, register context ownership, and interaction with `NativeProcessProtocol` thread lookup.
