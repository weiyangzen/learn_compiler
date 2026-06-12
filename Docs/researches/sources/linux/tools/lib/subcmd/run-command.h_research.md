# Research: sources/linux/tools/lib/subcmd/run-command.h

## Purpose
Declares child-process execution structures, error codes, and helper APIs for `libsubcmd`.

## Important APIs/Data Structures
`struct child_process` contains argv, pid, fd redirection fields, directory, env, result state, behavior bitfields, preexec callback, and optional in-child function. Error codes start at `ERR_RUN_COMMAND_FORK`; `IS_RUN_COMMAND_ERR()` identifies framework errors. Run flags include `RUN_COMMAND_NO_STDIN`, `RUN_EXEC_CMD`, and `RUN_COMMAND_STDOUT_TO_STDERR`.

## Control Flow
No standalone flow. Callers fill a zeroed `child_process`, call `start_command()`, handle pipes, and finish with `finish_command()`, or use `run_command()` for synchronous execution.

## Dependencies
Includes `unistd.h` for `pid_t`.

## Integration Points
Used by `pager.c`, command wrappers, and tools needing subprocess control.

## Risks
The fd ownership contract is strict and easy to misuse. `.err > 0` is explicitly unsupported. Bitfields assume zero initialization.

## Test/Build Signals
Compile tests should verify struct initialization and flag use. Runtime coverage belongs with `run-command.c`.
