# Research: sources/linux/io_uring/truncate.c

## Purpose
Implements io_uring `ftruncate`, allowing a file associated with the request to be truncated asynchronously.

## Important APIs/Data Structures
`struct io_ftrunc` stores the request file and target length. Public functions are `io_ftruncate_prep` and `io_ftruncate`.

## Control Flow
Prep rejects unused SQE fields, reads the target length from `sqe->off`, and forces async execution. Issue warns if called in nonblocking mode, calls `do_ftruncate(req->file, len, 0)`, and completes with the returned status.

## Dependencies
Depends on VFS/internal `do_ftruncate`, core request completion helpers, and file lookup performed by generic io_uring request setup.

## Integration Points
Operation dispatch wires `IORING_OP_FTRUNCATE` to these functions. It mirrors other blocking file operations that force async during prep.

## Risks
Incorrect SQE validation could allow ambiguous ABI fields. Because truncate can block and alter filesystem state, it must remain async-forced and use the request's resolved file.

## Test/Build Signals
Build validates `do_ftruncate` access through internal fs include. Runtime signals include successful truncate, invalid SQE field rejection, and async execution.
