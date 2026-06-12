# Research: sources/linux/include/trace/events/capability.h

## Purpose
This header defines the `capability` trace system event for Linux capability checks. It records the credentials, target namespace, namespace that made the credential capable, requested capability, and result.

## Important APIs/Data Structures
The single tracepoint is `cap_capable`. It accepts `const struct cred *`, target `struct user_namespace *`, capable namespace pointer, capability number, and return code. It records the capable namespace only when the result is success.

## Control Flow
Common capability-check code calls the tracepoint after determining whether a credential is effective in the target namespace. The event snapshots pointers and scalar values, then prints them in a compact diagnostic format.

## Dependencies
It includes `linux/cred.h`, `linux/tracepoint.h`, and `linux/user_namespace.h`.

## Integration Points
The event integrates with `commoncap.c` style checks and lets tracing users observe capability decisions under `capability:cap_capable`.

## Risks
Pointer values and capability decisions are security-sensitive. The tracepoint intentionally records NULL for `capable_ns` on failure, so consumers must not assume the argument value is preserved in denied cases.

## Test/Build Signals
Signals include successful generation of `capability/cap_capable`, trace output for both allowed and denied checks, and correct NULL capable namespace reporting when `ret` is nonzero.
