# Research: sources/icecream/daemon/serve.cpp

## Purpose
This file creates the daemon-side compile worker process for a single job. It prepares temporary output locations, validates the requested environment, forks a child, delegates the actual compiler execution to `work_it()`, and streams result messages plus object-file contents back to the client.

## Important APIs/Data Structures
- Global `nice_level`: shared daemon compile niceness control.
- `error_client(MsgChannel*, string)`: sends human-readable `StatusTextMsg` errors for newer protocol versions.
- `write_output_file()`: streams a compiled object or `.dwo` file as `FileChunkMsg` messages followed by `EndMsg`.
- `handle_connection(...)`: exported entrypoint declared in `serve.h`; creates the child process and owns result/cleanup behavior.
- Job statistics array indexed by `JobStatistics::job_stat_fields` from `workit.h`.

## Control Flow
1. `handle_connection()` creates a pipe used to return compile statistics to the parent daemon process and then forks.
2. The parent closes the write end, returns the child PID, and hands the read end back through `out_fd`.
3. The child:
   - applies the configured nice level,
   - validates and enters the requested compiler environment,
   - checks writable temporary storage,
   - chooses either a temporary object path or a synthetic build tree for DWARF fission jobs,
   - calls `work_it()` to run the compiler using preprocessed input from the client.
4. After `work_it()` returns, the child populates output-size statistics from the generated object and optional `.dwo` file, sends a `CompileResultMsg`, writes the stats array back to the parent pipe, and if compilation succeeded streams the output files to the client.
5. Error paths convert several failures into exit/status codes, with out-of-memory and disk-space conditions explicitly normalized for scheduler accounting.
6. The child finally unlinks generated files, removes temporary directories, deletes the transient `client` and `job` objects, and exits with the compile status.

## Dependencies
- Internal modules:
  - `workit.h` for `work_it()`.
  - `environment.h` for `chdir_to_environment()`.
  - `file_util.h` and `util.h` for path manipulation and directory creation.
  - `tempfile.h`, `logging.h`, `comm.h`, `job.h`, `exitcode.h`.
- System facilities:
  - `fork`, `pipe`, `fcntl`, `open`, `read`, `stat`, `unlink`.
  - temporary filesystem access under `/tmp`.

## Integration Points
- Called from `Daemon::handle_old_request()` in `daemon/main.cpp` when the daemon decides to compile a job locally.
- Sends `CompileResultMsg`, `FileChunkMsg`, and `EndMsg` back over the client `MsgChannel`.
- Returns a stats pipe and PID to `main.cpp`, which later packages those statistics into `JobDoneMsg` for the scheduler.
- Relies on `work_it()` to manage compiler stdin/stdout/stderr and exit-code classification.

## Risks
- The code duplicates lifecycle ownership across the parent daemon and child helper; pipe closure and object deletion must stay consistent with `main.cpp`.
- DWARF fission mode reconstructs client directory layouts in a temporary tree; path canonicalization bugs can break debug-info paths or output discovery.
- Environment validation only checks for a few expected files like `usr/bin/as`; partially corrupted environments can still fail later during actual compilation.
- Error mapping intentionally treats disk exhaustion like OOM for scheduling behavior, which is pragmatic but can obscure root cause in metrics.

## Test/Build Signals
- This file is part of the daemon build and is exercised by any remote compile integration test.
- Successful execution is signaled by `CompileResultMsg` followed by object chunks and by job statistics arriving on the parent pipe.
- Failure modes worth testing include missing environment files, unwritable temp directories, failed child compiler startup, and DWARF fission output handling.
