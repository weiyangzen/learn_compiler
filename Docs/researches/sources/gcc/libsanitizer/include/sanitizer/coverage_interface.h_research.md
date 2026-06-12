# Research: sources/gcc/libsanitizer/include/sanitizer/coverage_interface.h

## Purpose
Declares the small public interface for sanitizer coverage data dumping and reset operations.

## Important APIs/data structures
Exports three C functions: `__sanitizer_cov_dump()` to record and dump collected coverage, `__sanitizer_cov_reset()` to clear in-memory coverage state, and `__sanitizer_dump_coverage(const uintptr_t *pcs, uintptr_t len)` to write an explicit PC list grouped into `.sancov` files. There are no public structs in this header.

## Control flow
The interface is procedural and simple. A client either asks the runtime to dump its currently collected coverage, resets that state, or directly passes a PC array to be materialized into sancov output. The comments imply module-wise sorting during the explicit dump path.

## Dependencies
Includes `sanitizer/common_interface_defs.h` for ABI macros. Uses `uintptr_t` via that dependency rather than declaring its own helper types.

## Integration points
Implemented by sanitizer coverage runtimes and consumed by test harnesses, fuzzers, and possibly sandbox-integrated tools that coordinate with the common sanitizer sandbox API. The output file format link is the `.sancov` ecosystem rather than HWASan or ASan specifically.

## Risks
The header is intentionally tiny, so most risk sits in semantic expectations that are only lightly documented here: when data is accumulated, whether dumping is idempotent, and how reset interacts with concurrent instrumentation. There is also a minor maintenance risk in the include guard spelling (`SANITIZER_COVERAG_INTERFACE_H`), which is consistent internally but easy to misread.

## Test/build signals
The build signal is simply successful inclusion and linkage by coverage-enabled runtimes. Because there is no inline logic, behavioral confidence depends on integration tests that validate dump/reset ordering and generated `.sancov` files.
