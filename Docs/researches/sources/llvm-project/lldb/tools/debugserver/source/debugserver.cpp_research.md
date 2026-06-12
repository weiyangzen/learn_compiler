# Research: sources/llvm-project/lldb/tools/debugserver/source/debugserver.cpp

## Purpose

`debugserver.cpp` is the standalone debugserver executable entry point. It parses command-line options, establishes remote communication, launches or attaches to inferiors, serves platform-mode packets, handles process-state events, and cleans up on exit.

## Important APIs and Data Structures

- `RNBRunLoopMode` encodes startup, attach, launch, execute, platform, and exit states.
- Global state includes `g_remoteSP`, `g_pid`, lockdown/applist options, launch flavor, ASLR and detach-on-error flags.
- Major helpers include `RNBRunLoopGetStartModeFromRemote`, `RNBRunLoopLaunchInferior`, `RNBRunLoopLaunchAttaching`, `HandleProcessStateChange`, `RNBRunLoopInferiorExecuting`, `RNBRunLoopPlatform`, `ConnectRemote`, and port-bound callbacks.
- `g_long_options` and generated short option string drive `getopt_long_only` parsing.

## Control Flow

`main` sanitizes environment, configures signals/logging/architecture/options, initializes `RNBRemote`, determines start mode, optionally forwards environment, then runs a mode loop. Startup mode opens lockdown, TCP, file, or inherited-fd communication and waits for remote packets. Launch/attach modes call DNB process APIs, then connect the debugger if needed. Executing mode waits on `RNBContext` events, flushes stdio/profile data, handles sync or async packets based on target running state, reports stops once per stop count, and detaches or kills on read-thread shutdown depending on policy.

## Dependencies

Depends on Darwin/POSIX process, socket, signal, and scheduling APIs; DNB process/control APIs; `RNBRemote`, `RNBContext`, `RNBSocket`, `RNBServices`, `PseudoTerminal`, `DNBLog`, `DNBTimer`, `OsLogger`, and optional lockdown/SpringBoard/BackBoard/FrontBoard compile flags.

## Integration Points

It binds command-line UX to the lower DNB nub and RNB remote protocol layers. It uses `RNBSocket` for communication, `RNBServices` for applist, and `RNBRemote` for packet handling. External clients include LLDB remote debugging, platform-mode sessions, iOS lockdown service flows, named-pipe/Unix-socket parent handshakes, and direct fd embedding.

## Risks

Complex mode transitions make cleanup policy sensitive: communication loss while running can detach or kill depending on `--kill-on-error`. Launch flavor auto-detection for `.app` bundles depends on optional platform services. The `OpenFile` and `useFD` checks rely on `rnb_err_t` truthiness, so semantic changes to error constants could invert behavior. Option parsing has many interacting modes, and environment forwarding can expose host environment to inferiors.

## Test and Build Signals

Build signals include successful standalone debugserver builds under the selected feature macros and SDKs. Runtime signals include `--help`, `--version`, TCP/reverse/file/fd transports, launch, attach by PID/name/waitfor, platform mode packet handling, applist output, correct stop notifications, and clean detach/kill behavior on debugger disconnect.
