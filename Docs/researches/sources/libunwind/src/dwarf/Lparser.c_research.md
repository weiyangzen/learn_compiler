# Research: sources/libunwind/src/dwarf/Lparser.c

## Purpose
Instantiates the generic DWARF CFI parser/state-machine implementation for local libunwind builds.

## Important APIs/Data Structures
By including `Gparser.c`, it provides local-build definitions for `dwarf_step()`, `dwarf_make_proc_info()`, `dwarf_reg_states_iterate()`, and related cache/state helpers.

## Control Flow
All meaningful control flow is inherited from `Gparser.c`; this file exists to compile that behavior in the local symbol/configuration context.

## Dependencies
Depends on `<libunwind.h>` and `Gparser.c`.

## Integration Points
This wrapper is the local counterpart to the generic parser and is critical for ordinary in-process unwinding on platforms using the shared DWARF backend.

## Risks
Reviewers can easily underestimate its impact because the file is only a wrapper while the included code is one of the most complex parts of libunwind.

## Test/Build Signals
Any local unwinding test that steps through DWARF frames exercises this translation unit.
