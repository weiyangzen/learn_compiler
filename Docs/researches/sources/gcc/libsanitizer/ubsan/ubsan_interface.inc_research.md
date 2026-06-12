# Research: sources/gcc/libsanitizer/ubsan/ubsan_interface.inc

## Purpose
Lists the UBSan exported interface symbols in X-macro form so different build modes can generate import, export, or weak-registration code from a single source of truth.

## Important APIs/Data Structures
- Key APIs/symbols: `INTERFACE_FUNCTION`.

## Control Flow
There is no local logic; consumers define `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION` before including the file to materialize the symbol list in the shape they need.

## Dependencies
No direct `#include` dependencies are present in the file body; integration is controlled primarily by build selection and symbol naming.

## Integration Points
This file feeds Windows thunk generation and any other place that needs a synchronized list of exported UBSan runtime entry points.

## Risks
Forgetting to add a new handler symbol here would leave some build modes with an incomplete export/import surface even if the core runtime compiled fine.

## Test/Build Signals
Signals are strongest on Windows thunk builds and any platform that mass-registers or reexports UBSan interface symbols.
