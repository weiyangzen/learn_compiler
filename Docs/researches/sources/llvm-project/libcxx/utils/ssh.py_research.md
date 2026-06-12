# Research: sources/llvm-project/libcxx/utils/ssh.py

## Purpose
Remote libc++ test executor that stages an execution directory to a host over SSH/SCP, runs the test there, forwards stdin, and cleans up the remote temporary directory.

## Important APIs/Data Structures
The `main()` CLI accepts host, execution/temp directories, extra SSH/SCP arguments, codesign identity, environment values, verbosity, and a command. Local test executables are recognized by `.tmp.exe` and remapped to remote paths.

## Control Flow
It creates a remote temp directory with `mktemp`, optionally codesigns local test executables, tars `execdir`, copies and extracts it remotely, chmods test executables, builds a remote command sequence, runs it through SSH, then removes the remote directory in `finally`.

## Dependencies
Uses Python `argparse`, `os`, `posixpath`, `shlex`, `subprocess`, `sys`, `tarfile`, and `tempfile`; runtime requires `ssh`, `scp`, `tar`, and compatible remote shell utilities.

## Integration Points
Fits the same lit executor contract as `run.py` and can be selected via `%{executor}`.

## Risks
The computed quoted environment list is not used in the `export` command, so values with shell metacharacters are risky. Cleanup failure can mask earlier results because it uses `check=True`.

## Test/Build Signals
Verbose mode prints commands to stderr. The remote command return code becomes the executor return code.
