# Research: sources/llvm-project/compiler-rt/lib/xray/xray_never_instrument.txt

## Purpose

`xray_never_instrument.txt` is a matcher list intended for `-fxray-never-instrument` to keep XRay runtime functions from being instrumented.

## Important APIs and Data Structures

The file contains comments and one matcher: `fun:__xray*`, which matches functions whose symbols start with `__xray`.

## Control Flow

There is no runtime control flow. The compiler consumes this file when passed as an XRay never-instrument list and suppresses instrumentation for matching functions.

## Dependencies

It depends on compiler support for XRay instrumentation-list syntax and on build systems or users passing the file through `-fxray-never-instrument=<path>`.

## Integration Points

The matcher complements `XRAY_NEVER_INSTRUMENT` attributes in runtime source files. It protects exported runtime entry points such as patching, logging, and handler APIs from recursive instrumentation.

## Risks

If the list is not used, runtime symbols beginning with `__xray` could be instrumented depending on compiler options, causing recursion or reentrancy hazards. The list is intentionally broad; adding unrelated `__xray` symbols means they also remain uninstrumented.

## Test and Build Signals

Signals include compiler invocations accepting the list, generated object code lacking sleds for `__xray*` functions, and runtime tests showing XRay APIs do not recursively enter XRay handlers.
