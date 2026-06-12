# Research: sources/linux/include/linux/io_uring/net.h

## Purpose
This header declares the network-specific entry point for io_uring command handling. It isolates socket command support behind `CONFIG_IO_URING`.

## Important APIs/Data Structures
The only public function is `io_uring_cmd_sock(struct io_uring_cmd *cmd, unsigned int issue_flags)`. `struct io_uring_cmd` is forward declared so callers can include this header without pulling in the full command definition unless needed.

## Control Flow
When io_uring is enabled, network command dispatchers can call `io_uring_cmd_sock()` with the command object and core-provided issue flags. When io_uring is disabled, the inline stub immediately returns `-EOPNOTSUPP`.

## Dependencies
The header depends only on the forward declaration of `struct io_uring_cmd` and the `CONFIG_IO_URING` build option. The implementation lives outside this file.

## Integration Points
Networking code that supports io_uring commands includes this header to route socket command SQEs into the network command implementation. It also integrates with the generic `io_uring/cmd.h` command lifecycle.

## Risks
Callers must handle `-EOPNOTSUPP` in disabled builds. The `issue_flags` argument should remain the value supplied by io_uring core, matching the broader uring command contract.

## Test/Build Signals
Build coverage should include io_uring enabled and disabled configurations. Runtime tests should exercise supported socket uring commands and unsupported-command fallback paths.
