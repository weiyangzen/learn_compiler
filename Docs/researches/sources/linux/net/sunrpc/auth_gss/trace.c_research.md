# Research: sources/linux/net/sunrpc/auth_gss/trace.c

## Purpose
This file materializes RPCSEC_GSS tracepoints by defining `CREATE_TRACE_POINTS` before including `<trace/events/rpcgss.h>`. It has no local logic beyond making the trace event definitions instantiate exactly once for the auth_gss module.

## Important APIs/Data Structures
- The central API is the tracepoint header `<trace/events/rpcgss.h>`, included after relevant SunRPC and GSS headers provide type definitions.
- `CREATE_TRACE_POINTS` triggers tracepoint storage and helper generation for RPCGSS events.
- Included types come from `clnt.h`, `sched.h`, `svc.h`, `svc_xprt.h`, `auth_gss.h`, and `gss_err.h`.

## Control Flow
- Build-time preprocessing defines tracepoint bodies in this translation unit.
- Runtime control flow occurs in other files, such as `svcauth_gss.c`, which call trace helpers emitted from this file.

## Dependencies
- Depends on kernel tracing infrastructure and the event declarations in `<trace/events/rpcgss.h>`.
- Requires SunRPC request, task, service, and GSS error types to be visible before the trace header is expanded.

## Integration Points
- Provides the tracepoint definitions used by server and client RPCSEC_GSS paths for MIC failures, wrap/unwrap failures, sequence errors, and authentication events.
- Links into the auth_gss build so trace calls from multiple files resolve to one set of tracepoint symbols.

## Risks
- This file must remain the single instantiation point for `rpcgss` trace events; duplicate `CREATE_TRACE_POINTS` use would cause link-time symbol conflicts.
- Header include ordering matters because trace event prototypes reference SunRPC and GSS structures.

## Test/Build Signals
- Compile and link success for `auth_gss` confirms one tracepoint instantiation.
- Runtime validation can enable RPCGSS trace events under ftrace/perf and exercise GSS authentication paths to confirm event emission.
