# Research: sources/icecream/client/remote.cpp

## Purpose
This file implements the Icecream client’s remote compilation path. It parses environment selections, transfers toolchain archives when necessary, streams preprocessed input to a remote daemon, receives compile results and output files, and optionally repeats builds across multiple hosts to detect inconsistencies.

## Important APIs/Data Structures
Major entry points are `parse_icecc_version()`, `get_absfilename()`, and `build_remote()`, with heavy lifting in `build_remote_int()`, `write_fd_to_server()`, `receive_file()`, `maybe_build_local()`, and `md5_for_file()`. It uses `Environments`, `UseCSMsg`, `CompileJob`, `CompileFileMsg`, `CompileResultMsg`, `FileChunkMsg`, and host/environment maps that split on-disk archive paths from scheduler-visible version names.

## Control Flow
`build_remote()` first normalizes configured environments, chooses single-host or repeated-build mode from `ICECC_REPEAT_RATE`, and asks the local daemon for one or more remote hosts via `GetCSMsg`. For each remote build, `build_remote_int()` opens a channel to the chosen server, optionally transfers and verifies the environment tarball, sends the compile request, either streams a fresh preprocessor pipe or an existing preprocessed file, waits for `COMPILE_RESULT`, prints or colorizes remote stdout/stderr, and receives the resulting object and optional `.dwo` file; repeated-build mode preprocesses once, forks multiple workers, hashes outputs with MD5, and aborts if exit codes or object hashes differ.

## Dependencies
The implementation depends on Icecream messaging primitives from `comm.h`, client abstractions from `client.h`, temp file helpers, `md5.h`, `util.h`, `services/util.h`, and `pipes.h`. It also relies on POSIX file, socket, and process APIs plus protocol-version feature gates such as environment verification support and split DWARF handling.

## Integration Points
`main.cpp` delegates all distributed execution to this file after argument analysis and environment discovery. The file also cooperates with daemon-side environment installation/verification, local preprocessing from `call_cpp()`, host locking from `util.cpp`, and repeated-build integrity checks used as a correctness guardrail for the distributed system.

## Risks
This is one of the highest-risk files in the subset because it combines network protocol handling, forked preprocessing, environment transfer, feature negotiation, and fallback policy. There are many recovery paths that intentionally recompile locally on remote anomalies such as out-of-memory, unsupported caret diagnostics, missing files, or unverifiable environments; those branches preserve usability but can hide distributed regressions and create hard-to-reproduce behavior.

## Test/Build Signals
The file logs detailed trace output around host assignment, environment transfer size/compression, verification, repeated-build comparisons, and remote fallback causes. Build/runtime behavior is strongly affected by environment variables including `ICECC_VERSION`, `ICECC_REPEAT_RATE`, `ICECC_PREFERRED_HOST`, `ICECC_IGNORE_UNVERIFIED`, and `ICECC_ENV_COMPRESSION`, which makes those variables the main knobs for exercising different protocol branches.
