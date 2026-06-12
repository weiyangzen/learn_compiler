# Research: sources/linux/scripts/jobserver-exec

## Purpose
This Python wrapper runs a subprocess while reserving all available GNU make jobserver tokens and exposing the resulting parallelism value to the subprocess.

## Important APIs/Data Structures
The main API is `JobserverExec` imported from `../tools/lib/python/jobserver.py`. `main()` validates that a command was supplied and uses `with JobserverExec() as jobserver: jobserver.run(sys.argv[1:])`.

## Control Flow
The script prepends the kernel Python library directory to `sys.path`, imports `JobserverExec`, then enters its context manager. The context manager handles jobserver token acquisition and release; this file delegates the actual subprocess launch to `run()`.

## Dependencies
It depends on Python 3, the adjacent `tools/lib/python/jobserver.py` library, GNU make jobserver environment when present, and the command being run.

## Integration Points
Kbuild can wrap tools that need to know or reserve build parallelism without directly understanding make jobserver file descriptors.

## Risks
This wrapper is thin; failures in the external jobserver library or missing library path are fatal. Incorrect invocation without a command exits with usage text. Behavior outside a make jobserver context depends on `JobserverExec`.

## Test/Build Signals
Signals are successful execution of the child command, a `PARALLELISM` environment value visible to the child, and release of reserved job tokens after the subprocess exits.
