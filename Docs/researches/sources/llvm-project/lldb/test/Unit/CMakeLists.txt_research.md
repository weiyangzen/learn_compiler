# Research: sources/llvm-project/lldb/test/Unit/CMakeLists.txt

## Purpose

This CMake file wires LLDB unit tests into LLVM's lit infrastructure. It creates a dependency target for unit-test prerequisites, configures the lit site file, and defines the `check-lldb-unit` target.

## Important APIs and Data Structures

- `add_custom_target(lldb-unit-test-deps)` creates the aggregate dependency target.
- `add_dependencies(lldb-unit-test-deps lldb-test-depends)` ensures unit tests depend on LLDB's broader test prerequisites.
- `add_lit_testsuites(LLDB-UNIT ...)` registers the unit suite group with lit.
- `configure_lit_site_cfg(...)` generates the build-tree `lit.site.cfg.py`.
- `add_lit_testsuite(check-lldb-unit ...)` creates the explicit CMake target for running LLDB unit tests.

## Control Flow

CMake first declares `lldb-unit-test-deps`, places it in the `LLDB/Tests` folder, and attaches `lldb-test-depends`. It registers a lit suite rooted at the source directory, then generates a site configuration from `lit.site.cfg.py.in` with `lit.cfg.py` as the main config. Finally, it defines `check-lldb-unit` over the binary directory, excludes it from `check-all`, and makes it depend on `lldb-unit-test-deps`.

## Dependencies

The file depends on LLVM/LLDB CMake helper macros, the generated LLDB test dependency graph, `lit.site.cfg.py.in`, and the neighboring `lit.cfg.py`. Actual test binaries are expected under the build tree's `unittests` directory.

## Integration Points

`check-lldb-unit` is the user-facing test target created here. The generated site configuration supplies the variables consumed by `test/Unit/lit.cfg.py`, which then uses GoogleTest discovery to find binaries.

## Risks

If `lldb-test-depends` is incomplete, unit test binaries or runtime helpers may not exist when lit runs. Because the target is `EXCLUDE_FROM_CHECK_ALL`, CI or local workflows must explicitly include it if LLDB unit tests are required. Incorrect site configuration paths would cause lit to load stale or missing build settings.

## Test and Build Signals

Build signals include creation of the `lldb-unit-test-deps` and `check-lldb-unit` targets and generation of `lit.site.cfg.py` in the unit test binary directory. Runtime signals include GoogleTest binaries being discovered under `lldb_obj_root/unittests` and `ninja check-lldb-unit` executing without missing dependency errors.
