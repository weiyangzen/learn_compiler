# Research: sources/icecream/client/main.cpp

## Purpose
This is the client executable entry point for both `icecc` and `icerun`. It parses command-line mode, configures logging and signal handling, negotiates with the local daemon for environment and remote host selection, and decides whether the job runs remotely or locally.

## Important APIs/Data Structures
Important local helpers include `dcc_show_usage()`, `icerun_show_usage()`, `create_native()`, `get_local_daemon()`, `debug_arguments()`, and the RAII-style `ArgumentExpander` that expands `@responsefile` arguments. The main function coordinates a `CompileJob`, a `MsgChannel*` to the local daemon, an `Environments` collection, and state flags such as `local`, `icerun`, and `fulljob`.

## Control Flow
Startup expands response files, configures debug level from `ICECC_DEBUG`, sets the working directory on the `CompileJob`, and infers mode from `argv[0]` or explicit subcommands like `--build-native`. It then enforces recursion safeguards, opens a connection to the local daemon unless `ICECC=disable`, parses compiler arguments via `analyse_argv()`, folds in `ICECC_EXTRAFILES`, resolves the environment either from `ICECC_VERSION` or `GetNativeEnvMsg`, and attempts `build_remote()`; remote failures that raise `remote_error` or `client_error` downgrade to local execution, after which the file coordinates `JobLocalBeginMsg`/`JOB_LOCAL_BEGIN` with the daemon before calling `build_local()`.

## Dependencies
This unit depends on `client.h`, `platform.h`, `util.h`, `argv.h`, `comm.h`, and external messaging/service types like `MsgChannel`, `Service::createChannel()`, `GetNativeEnvMsg`, `JobLocalBeginMsg`, and `EndMsg`. It also uses POSIX signal, filesystem, and rusage APIs.

## Integration Points
It is the central orchestrator that ties together `local.cpp`, `remote.cpp`, `safeguard.cpp`, and utility helpers. It also shells out to `icecc-create-env` through `create_native()`, speaks the Icecream protocol to the daemon, and honors a broad set of environment variables that alter scheduling, environment selection, diagnostics, and fallback behavior.

## Risks
This file carries most of the client’s policy logic, so behavior can shift unexpectedly when protocol-version checks, environment parsing, or daemon fallback handling change. Because remote failure is intentionally recoverable in many branches, subtle daemon/protocol regressions can be masked by silent local recompilation unless logs are inspected.

## Test/Build Signals
User-facing build signals include `--help`, `--version`, and logging around daemon discovery, native environment lookup, and remote exception fallback. The code has explicit timeout choices for environment creation and local-job admission, so stalls in those protocol phases are visible as runtime hangs or warnings rather than compile-time failures.
