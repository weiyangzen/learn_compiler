# Research: sources/gcc/libstdc++-v3/testsuite/experimental/net/internet/resolver/ops/lookup.cc

## Purpose
- This file is a targeted Networking TS test for `net/internet/resolver/ops`, verifying that the named component exposes the expected constructors, observers, conversions, or error handling on the supported target.

## Important APIs/Data Structures
- Primary library surface: `experimental::net`, `error_code`, `ip::tcp::resolver`, `ip::resolver_errc::service_not_found`, `ip::resolver_base::numeric_host`, `ip::tcp::resolver::numeric_service`, `system_error`, `io_context` ....
- Local test entrypoints are `test01, test02, test03, main`; they partition the scenario into small independent assertions.
- Runtime checks are expressed with the testsuite `VERIFY` macro, so failures map directly to the specific semantic property being asserted.
- `std::error_code` overloads are exercised alongside throwing overloads, so the test covers both non-throwing and exception-based integration paths.

## Control Flow
- Control starts in `test01` and proceeds through `test02, test03` before `main` dispatches them in source order.
- The core checks iterate over small tables of inputs, which lets one function cover several path spellings, addresses, allocators, or buffer shapes without extra harness machinery.
- Error-path validation is split between explicit error-code calls and exception assertions, so the control flow checks both success and failure entrypoints.

## Dependencies
- Direct header dependencies are `<experimental/internet>`, `<testsuite_hooks.h>`.
- The file depends on the libstdc++ testsuite harness via `testsuite_hooks.h`, mainly for `VERIFY` and consistent failure reporting.
- Networking tests depend on the DejaGnu `net_ts` option set and target capabilities, so they are intentionally tied to platform socket support.

## Integration Points
- It exercises the Networking TS facade through the public headers rather than internal hooks, so the report reflects how libstdc++ exposes the feature to downstream code.
- Run-mode placement means the file participates in the executable testsuite pipeline and therefore also checks basic linkability and target runtime behavior.

## Risks
- Networking cases are exposed to host configuration, service databases, and platform socket behavior; failures can come from the environment as well as from library regressions.
- Run tests have narrow input sets, so they are effective regression tripwires but not exhaustive behavioral proofs for the component.

## Test/Build Signals
- DejaGnu directives: `// { dg-do run { target c++14 } }`, `// { dg-require-effective-target net_ts_ip }`, `// { dg-add-options net_ts }`, `// { dg-xfail-run-if "io_context requires a working pipe" { *-*-rtems* } }`.
- The file contains 21 `VERIFY` assertion(s), indicating explicit runtime oracle checks rather than passive smoke coverage.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
