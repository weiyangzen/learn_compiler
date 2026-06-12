# Research: sources/llvm-project/libcxx/include/__pstl/dispatch.h

## Purpose
Implements compile-time PSTL backend dispatch. It selects the first backend in a backend configuration that provides a concrete algorithm specialization.

## Important APIs/Data Structures
Important templates are `__is_implemented_v`, `__cant_find_backend_for`, `__find_first_implemented`, and alias `__dispatch<_Algorithm, _BackendConfiguration, _ExecutionPolicy>`.

## Control Flow
Template substitution checks whether `_Algorithm<_Backend, _ExecutionPolicy>` is complete enough for `sizeof`. `__find_first_implemented` recursively scans `__backend_configuration` from first to last and returns a `type_identity` for the first implemented algorithm. Empty configurations trigger a static assertion.

## Dependencies
Depends on `backend_fwd.h`, conditional/type identity traits, `enable_if`, integral constants, and C++17 mode.

## Integration Points
Default backend algorithms use this alias to call basis operations from the selected backend stack. Frontend algorithms ultimately use it through `__handle_exception`.

## Risks
The implementation-detection technique depends on incomplete-type `sizeof` SFINAE. Diagnostics can be template-heavy when no backend matches. Backend ordering is semantically significant.

## Test/Build Signals
Compile tests should verify first-match ordering, fallback to default backend, and clear failure when no algorithm specialization exists for a policy.
