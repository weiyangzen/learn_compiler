# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBSocket.h

## Purpose

`RNBSocket.h` defines the debugserver communication object that owns a single active transport descriptor and exposes connection, read, write, and teardown operations.

## Important APIs and Data Structures

- `RNBSocket` owns `m_fd`, optional lockdown state, and a thread-safe `DNBTimer`.
- Public methods cover listen/connect, inherited descriptor adoption, optional lockdown service check-in, file opening, disconnect, packet read/write, connection state, and socket option setup.
- Copy construction is deleted to prevent double ownership of the descriptor.

## Control Flow

Clients construct an `RNBSocket`, connect it by listen/connect/useFD/open-file/lockdown, exchange packets with `Read` and `Write`, then disconnect explicitly or via destructor. `IsConnected` reflects whether `m_fd` is not `-1`.

## Dependencies

Depends on `DNBTimer`, `RNBDefs`, POSIX socket types, `<string>`, and optional lockdown declarations.

## Integration Points

Embedded in `RNBRemote` communication handling and used by debugserver entry points. The callback typedef is used by debugserver to communicate the port chosen by `Listen` through named pipes or Unix sockets.

## Risks

Ownership is manual and fd-oriented; incorrect `useFD` calls can transfer descriptors without duplication. `SaveErrno` is declared but not implemented in the listed source, so users should not assume close-time errno preservation here.

## Test and Build Signals

Header build success verifies declarations match implementation and optional lockdown types. Runtime signals are visible through `RNBRemote` read-thread startup, packet exchange, and destructor cleanup.
