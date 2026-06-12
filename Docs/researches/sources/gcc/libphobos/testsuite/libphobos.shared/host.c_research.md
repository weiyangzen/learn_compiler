# Research: sources/gcc/libphobos/testsuite/libphobos.shared/host.c

## Purpose
This test host exercises dynamic loading and unloading of two shared plugins that depend on the D runtime. It validates that plugin initialization, execution, teardown, and reload behavior remain correct across repeated `dlopen`/`dlclose` cycles.

## Important APIs/data structures
- Uses POSIX dynamic loader APIs: `dlopen`, `dlsym`, and `dlclose`.
- Resolves three symbol families from each plugin: `plugin_init`, `plugin_term`, and `runTests`.
- Builds plugin paths by taking `argv[0]`'s directory and appending `plugin1.so`, then mutating the filename in place to `plugin2.so`.
- On FreeBSD and DragonFly, it preloads a D runtime shared object from `argv[1]` as a platform-specific workaround.

## Control flow
- Optionally preload the runtime library on FreeBSD/DragonFly and assert the handle is valid.
- Derive the host binary directory from `argv[0]`, allocate a mutable filename buffer, and load `plugin1.so` then `plugin2.so`.
- Resolve function pointers from both plugins and assert both plugins initialize and pass `runTests`.
- Terminate and unload plugin 1, then confirm plugin 2 still passes tests.
- Reload plugin 1, re-resolve its entry points, and confirm both plugins can still initialize and run.
- Terminate and unload plugin 2, verify plugin 1 still works, then terminate/unload plugin 1.
- Free the filename buffer and close the preloaded runtime handle on the affected BSD targets.

## Dependencies
- Standard C library allocation/string routines plus `<dlfcn.h>` and `<assert.h>`.
- Runtime-provided plugin shared objects exporting `plugin_init`, `plugin_term`, and `runTests`.
- On FreeBSD/DragonFly, an explicit runtime shared library path passed as `argv[1]`.

## Integration points
- Part of `libphobos.shared` tests, so it integrates with the testsuite's shared-library coverage rather than the main library build.
- Exercises interoperability between a C host process, the system dynamic loader, and D plugin code loaded from shared objects.
- The platform-specific preload behavior documents a historical loader issue tracked as Bugzilla 14824.

## Risks
- The code assumes `argv[0]` contains a slash; without one, `strrchr(argv[0], '/')` would return `NULL` and cause undefined behavior.
- Most `dlsym` results are not checked for `NULL` before first use; failure becomes an assertion or invalid call rather than a structured error.
- The filename mutation logic is compact but brittle: it depends on the literal `plugin1.so` buffer layout and index arithmetic.
- Platform behavior differences are only partially abstracted; the BSD workaround is hardcoded and other loader quirks would require source edits.

## Test/build signals
- Passing execution returns `EXIT_SUCCESS` after all assertions hold.
- Any loader, symbol-resolution, plugin state, or unload ordering problem aborts via `assert`.
- The test is specifically sensitive to repeated unload/reload sequences and cross-plugin independence after one plugin is removed.
