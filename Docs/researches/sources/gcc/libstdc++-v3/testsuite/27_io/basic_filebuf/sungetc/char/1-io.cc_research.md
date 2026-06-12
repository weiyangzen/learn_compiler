# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_filebuf/sungetc/char/1-io.cc

## Purpose
- Exercises `std::basic_filebuf::sungetc` behavior for this mode/bug scenario, checking whether characters can be put back and read positions are updated correctly.
- The source pulls in `<fstream>`, `<testsuite_hooks.h>`, `<testsuite_io.h>`.
- The exercised API surface includes `sputc`, `sungetc`, `sbumpc`, `sgetc`, `open`.

## Important APIs/Data Structures
- Key stream types/facets appearing in the file include `std::ios_base`.
- Embedded fixture literals such as `"tmp_sungetc_1io.tst"` drive the scenario setup.
- The file carries dg directives for environment gating: `{ dg-require-fileio "" }`.

## Control Flow
- `main` dispatches `test01()`.
- Runtime control flow is assertion-driven through `VERIFY`, checking conditions such as `!fb_01.write_position(`; `!fb_01.read_position(`; `c2 == 'v' ); // c2 != traits_type::eof(`; `strmsz_1 + 1 == strmsz_2`, before terminating.
- Setup typically constructs a stream/buffer, mutates mode or locale state, performs the targeted operation, and then inspects state bits, positions, or extracted values.

## Dependencies
- It depends on the libstdc++ testsuite harness, especially `testsuite_hooks.h` for `VERIFY` assertions, `testsuite_io.h` for helper buffers/facets/file fixtures.
- Standard-library dependencies are centered on `<fstream>`.
- Execution is gated by harness prerequisites such as real file I/O support.

## Integration Points
- The case integrates with the testsuite’s temporary-file workflow, creating or consuming named fixtures and relying on the harness to manage auxiliary files where declared.

## Risks
- Single-character output tests are sensitive to buffer state, openmode combinations, and overflow behavior at capacity boundaries.
- Putback tests depend on buffer cursor invariants and can fail if get-area management or mode switching changes.

## Test/Build Signals
- Harness signals come from dg directives: `{ dg-require-fileio "" }`.
- This is primarily a run-time signal: passing means the executable reaches the end without `VERIFY` failures or uncaught exceptions.
- The file contains 9 visible `VERIFY` assertions, which are the main behavioral oracle for the case.
