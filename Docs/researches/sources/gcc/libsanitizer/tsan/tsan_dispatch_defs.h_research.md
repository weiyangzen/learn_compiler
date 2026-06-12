# Research: sources/gcc/libsanitizer/tsan/tsan_dispatch_defs.h

## Purpose
Supplies minimal libdispatch/GCD type declarations so TSan can build dispatch interceptors without including Apple system headers directly.

## Important APIs/Data Structures
- Opaque dispatch object typedefs produced by `DISPATCH_DECL`.
- Function/block types: `dispatch_function_t`, `dispatch_block_t`, `dispatch_io_handler_t`.
- Scalar aliases: `dispatch_once_t`, `dispatch_time_t`, `dispatch_fd_t`, `dispatch_io_type_t`, `dispatch_io_close_flags_t`.
- External declarations for `dispatch_get_context`, retain/release, and dispatch data destructor blocks.

## Control Flow
This header does not execute logic; it gives the interceptor files enough ABI surface to declare and wrap libdispatch APIs.

## Dependencies
Depends only on sanitizer internal definitions and compiler support for blocks syntax.

## Integration Points
Consumed primarily by `tsan_interceptors_libdispatch.cpp`, allowing TSan to stay decoupled from SDK header availability and deployment-target differences.

## Risks
These are ABI assumptions rather than validated SDK headers. If Apple changes key type layouts or signatures, interceptors could compile but mis-handle runtime calls.

## Test/Build Signals
Successful compilation of libdispatch interceptors and runtime interception tests on Apple platforms are the practical signals. The file’s minimalism is intentional and should be reviewed against the intercepted signatures when SDKs evolve.
