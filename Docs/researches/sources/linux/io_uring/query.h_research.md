# Research: sources/linux/io_uring/query.h

## Purpose
Declares the query registration helper used to serve `IORING_REGISTER_QUERY` requests.

## Important APIs/Data Structures
The only exported API is `int io_query(void __user *arg, unsigned nr_args)`. The header includes `linux/io_uring_types.h` for io_uring type context and uses an include guard `IORING_QUERY_H`.

## Control Flow
The header does not implement flow; it connects registration dispatch to the implementation in `query.c`, where user query headers are copied, validated, answered, and copied back.

## Dependencies
Relies on kernel `__user` annotations and io_uring type definitions. The concrete ABI structs are included by the implementation from the public query header.

## Integration Points
Included by `register.c` so register dispatch can call `io_query` for both ring-bound and blind query registration.

## Risks
Since the query mechanism is ABI-facing, signature changes here would break register dispatch and userspace query compatibility. The header intentionally keeps a narrow surface.

## Test/Build Signals
Build signal is successful linkage from `register.c` to `query.c`. Runtime signal is successful `IORING_REGISTER_QUERY` from both normal and blind registration paths.
