# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_filebuf/sputc/char/2-io.cc

## Purpose
- Exercises `std::basic_filebuf::sputc` behavior for this mode/bug scenario, validating single-character output, pointer movement, and overflow-related return values.
- The source pulls in `<fstream>`, `<testsuite_hooks.h>`, `<testsuite_io.h>`.
- The exercised API surface includes `sputc`, `open`.

## Important APIs/Data Structures
- Embedded fixture literals such as `" }
// { dg-additional-files "`, `"filebuf_virtuals-1.txt"`, `"tmp_sputc_2io.tst"` drive the scenario setup.
- The file carries dg directives for environment gating: `{ dg-require-fileio "" }`; `{ dg-additional-files "filebuf_virtuals-1.txt" }`.

## Control Flow
- `main` dispatches `test05()`.
- Runtime control flow is assertion-driven through `VERIFY`, checking conditions such as `fb_03.unbuffered(`; `c1 == 'b'`; `c2 == 'd'`; `fb_03.unbuffered(`.
- Setup typically constructs a stream/buffer, mutates mode or locale state, performs the targeted operation, and then inspects state bits, positions, or extracted values.

## Dependencies
- It depends on the libstdc++ testsuite harness, especially `testsuite_hooks.h` for `VERIFY` assertions, `testsuite_io.h` for helper buffers/facets/file fixtures.
- Standard-library dependencies are centered on `<fstream>`.
- Execution is gated by harness prerequisites such as real file I/O support, auxiliary fixture files copied by the harness.

## Integration Points
- The case integrates with the testsuite’s temporary-file workflow, creating or consuming named fixtures and relying on the harness to manage auxiliary files where declared.

## Risks
- Single-character output tests are sensitive to buffer state, openmode combinations, and overflow behavior at capacity boundaries.

## Test/Build Signals
- Harness signals come from dg directives: `{ dg-require-fileio "" }`; `{ dg-additional-files "filebuf_virtuals-1.txt" }`.
- This is primarily a run-time signal: passing means the executable reaches the end without `VERIFY` failures or uncaught exceptions.
- The file contains 4 visible `VERIFY` assertions, which are the main behavioral oracle for the case.
