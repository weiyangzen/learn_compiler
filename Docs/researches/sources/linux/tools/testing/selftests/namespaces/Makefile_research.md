# Research: sources/linux/tools/testing/selftests/namespaces/Makefile

## Purpose
This Makefile defines the namespace selftest programs built and run by the Linux kselftest framework. It groups tests for namespace IDs, file handles, initial namespace inode constants, active reference accounting, `listns()`, permission checks, `SIOCGSKNS`, credential changes, stress cases, pagination regressions, and pidfd `setns()` regressions.

## Important APIs/Data Structures
`TEST_GEN_PROGS` is the central data structure: it enumerates every generated test binary in this directory. `CFLAGS` adds warnings, no optimization, debug symbols, kernel header include paths, and tools include paths. `LDLIBS += -lcap` links libcap for tests that inspect or drop capabilities.

## Control Flow
The file declares compiler/linker settings, populates `TEST_GEN_PROGS`, includes `../lib.mk`, and then adds explicit prerequisites on `../filesystems/utils.c` for tests that use user namespace or pidfd utility helpers. kselftest's `lib.mk` supplies the common build rules.

## Dependencies
The namespace tests depend on kernel UAPI headers through `$(KHDR_INCLUDES)`, shared selftest/tool headers through `$(TOOLS_INCLUDES)`, libcap, and the common kselftest `lib.mk`. Several binaries also depend on `../filesystems/utils.c` for helpers such as `setup_userns()` and `get_userns_fd()`.

## Integration Points
This file is the build integration point for `tools/testing/selftests/namespaces`. Adding a C test without adding it to `TEST_GEN_PROGS` would leave it unbuilt by the normal kselftest target. Adding a test that uses filesystem utilities should also add the explicit `$(OUTPUT)/program: ../filesystems/utils.c` prerequisite.

## Risks
The Makefile assumes libcap is available for the full suite. It also centralizes a mixed set of tests, so missing prerequisites can show up as link failures in only some generated binaries. Because several tests require recent namespace UAPI definitions, stale kernel headers can cause compile failures even if the host kernel has the runtime feature.

## Test/Build Signals
Successful build should produce all binaries named in `TEST_GEN_PROGS`. Link failures around capability symbols indicate libcap setup problems. Missing utility symbols indicate a test that needs `../filesystems/utils.c` was not given an explicit dependency.
